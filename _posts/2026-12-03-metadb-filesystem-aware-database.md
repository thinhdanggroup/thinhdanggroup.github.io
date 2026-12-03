---
title: "MetaDB: What Happens When You Stop Treating the Database Under Your Filesystem as a Black Box"
description: "Baidu's MetaDB beats a general-purpose database 2.2x-4.1x on throughput by sharding on the directory tree, deferring quota updates, and keeping MVCC tombstones out of storage."
tags:
    - Databases
    - Distributed Systems
    - Performance
    - System Design
categories:
    - databases
header:
    overlay_image: /assets/images/metadb-filesystem-aware-database/banner.webp
    overlay_filter: 0.5
    teaser: /assets/images/metadb-filesystem-aware-database/teaser.webp
toc: true
toc_sticky: true
---

Point every client in a load test at the same directory and a general-purpose database's `create` throughput falls by a factor of ten — from roughly 60,000 QPS uncontended down to about 6,000 QPS once every request lands on the same parent. That isn't a pathological edge case. It's a normal afternoon at Baidu, where a single hot directory can take heavy concurrent `mkdir` and `create` traffic that, by the filesystem's own rules, should be cheap single-directory writes.

The database doesn't know that rule. It shards rows by hash or range like any other table, scatters a hot directory's children across machines, and turns what should be a local write into a distributed transaction every single time. That's the problem Baidu's engineers describe in the MetaDB paper: for years they treated the database underneath their storage systems as a black box, and the metadata workload paid for it. MetaDB is the fix, and it's been running in production for more than five years — scaling in a single cluster past 1,000 metadata nodes, tens of trillions of records, and exabyte-scale storage, behind BOS (object storage), Mantle (hierarchical object storage), and CFS (a POSIX-compliant distributed filesystem).

## Three ways a database forgets it's holding a filesystem

The paper names the mismatch in three parts. First, a **data model mismatch**: file-system metadata is a tree, but range and hash sharding are flat, so entries belonging to the same parent directory routinely end up on different shards. A plain `mkdir` that should touch one node now needs a distributed transaction.

Second, a **transaction model mismatch**: a general-purpose database applies one atomicity model to every record, but metadata updates don't all need the same guarantee. Some fields do need strict consistency. A directory's `modify_time` field doesn't — its final value is just whichever update committed with the largest timestamp, so it only needs to converge.

Third, a **storage mismatch**: classic MVCC persists every tombstone to support long-running transactions. Metadata transactions finish in under 10 milliseconds. Keeping tombstones around for transactions that never run long is pure write amplification with no corresponding benefit.

None of these is a performance bug you can tune away. They're architectural defaults built for a different workload, and MetaDB's three changes map one-to-one onto the three mismatches.

## Shard boundaries that follow the directory tree

MetaDB's metadata table is keyed by `(parent_id, name)`, so a directory's own attribute row sits next to all of its children by construction. The part that makes this survive growth is the sharding rule: instead of splitting an oversized shard at an arbitrary boundary, MetaDB splits it at a `group_key` boundary, where `group_key` is set to the parent directory's ID. A directory and its direct children never get separated by a split.

Sketched out, naive hash sharding and MetaDB's scheme diverge exactly where it matters:

```python
# naive: scatters a directory's children across shards
def shard_naive(parent_id, name, num_shards):
    return hash((parent_id, name)) % num_shards

# MetaDB: splits only ever fall on a group_key (parent_id) boundary,
# so every child of a given parent stays behind the same shard
def shard_by_group_key(parent_id, shard_ranges):
    for shard in shard_ranges:
        if shard.start <= parent_id < shard.end:
            return shard.id
    raise ValueError("no shard owns this group_key")
```

The payoff shows up because of how skewed the real workload is: over 97% of operations — `mkdir`, `create`, `delete` — touch exactly one directory, and cross-directory `rename` is under 3%. Once single-directory writes stay inside one shard, the 10x hotspot collapse at the top of this post mostly goes away. The one thing this trades away is handling for directories so large they can't fit in any one shard — MetaDB calls these jumbo shards, and they need separate handling because a group_key split can't subdivide them further.

## Move the part of the update that can wait

Not every field on a directory's attribute row needs to commit inside the same transaction as the write that touched it. A `create` updates the new file's own row, but it also needs to bump the parent's `num_children` and `modify_time` — and if quota or a secondary index tracks that directory, those need updating too.

MetaDB's observation is that these auxiliary updates have **aggregatable semantics**. The final value of `num_children` is just the sum of all the deltas from concurrent writers; the final `modify_time` is whichever committed with the largest timestamp. Neither needs strict serialization with the primary write, so MetaDB stops updating them synchronously and moves them off the critical path, combining concurrent deltas through aggregation instead of forcing them through a shared row lock.

Quota and secondary-index updates get the same treatment through an asynchronous bypass, for a reason that's almost funny once you see it: Baidu's own quota system is post-paid billing with hourly settlement, so a few minutes of propagation delay between a file write and its quota update is invisible to anyone downstream. The consistency the transaction model was enforcing wasn't needed by the system consuming it.

## An MVCC engine built for millisecond transactions

The last mismatch is storage. Because metadata transactions finish in a few milliseconds, MetaDB keeps multiple committed versions and MVCC tombstones **only in memory**. When it flushes, it prunes that multi-version state down to the single latest committed value per key before writing to the persistent key-value store. Deletions skip the in-memory tombstone path entirely and go straight to an LSM-tree tombstone in persistent storage — so MVCC tombstones never pile up on disk, which removes a double-tombstone penalty and the read amplification that comes with it.

One more detail here is worth keeping: before an in-memory table is flushed, MetaDB holds it slightly longer than the 5-second transaction timeout, specifically so any transaction still reading an older version has time to finish first. And because metadata deletions cluster spatially — a directory tree getting cleaned up tends to delete a contiguous range, not a scattered one — MetaDB tracks deletion density per key range and triggers compaction only on the range that's actually hot, instead of waiting on a global threshold or recompacting an entire shard.

## What it costs, and what it buys

In a 10-node production cluster under `mdtest` load, MetaDB cuts latency 23.1%–75.0% and delivers 2.2x–4.1x the throughput of the general-purpose database it replaced. Across production more broadly, Baidu reports this lets MetaDB run on roughly half as many metadata machines. None of that comes free: MetaDB is purpose-built for tree-shaped, short-transaction metadata workloads, and every one of its wins — group_key sharding, aggregatable off-critical-path updates, in-memory-only MVCC — depends on assumptions (single-directory locality, tolerable eventual consistency for auxiliary fields, millisecond transactions) that don't hold for a general relational workload. You wouldn't run your billing ledger on this design. You would run your filesystem's metadata on it, specifically because a filesystem is the one workload where those assumptions are simply facts.

## Key takeaways

- A database that doesn't know its data is tree-shaped will shard a hot directory across machines and turn single-directory writes into distributed transactions — the fix is aligning shard splits with the tree, not tuning the shard count.
- Not every field needs the same consistency guarantee as the write that triggered it; aggregatable fields (sums, max-timestamp) can move off the critical path entirely.
- MVCC tombstones only need to live as long as the transactions that might read them — for sub-10ms transactions, that's "in memory, briefly," not "on disk, forever."

## Further reading

- [MetaDB: Putting File-System Structure Back into Distributed Databases (arXiv:2610.32247)](https://arxiv.org/html/2610.32247)
