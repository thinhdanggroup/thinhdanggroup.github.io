---
title: "DbgOS: An Operating System With No Threads, No Locks, and No Blocking Calls"
description: "Tim Misiak's hobby kernel swaps threads for the 1973 actor model, and the real payoff is swapping live code with no reboot and no lost state."
tags:
    - Rust
    - Concurrency
    - System Design
categories:
    - distributed-systems
header:
    overlay_image: /assets/images/dbgos-actor-model-hot-swap/banner.webp
    overlay_filter: 0.5
    teaser: /assets/images/dbgos-actor-model-hot-swap/teaser.webp
toc: true
toc_sticky: true
---

You find the bug in the storage driver at 2 a.m.: a buffer gets freed twice under
contention, and it only reproduces under real load. You write the one-line fix.
Shipping it means restarting the machine, because the driver lives in kernel space
and every open session, every bit of state that was sitting in RAM, evaporates with
the reboot. The fix is trivial. The cost of applying it is not.

Tim Misiak's hobby project, DbgOS, is built around the bet that this tradeoff isn't
actually required — not by rewriting the driver model, but by removing threads and
locks from the kernel entirely and replacing them with something older than either:
the actor model.

## The thread count you never check

Threads feel free. They're not. While writing his post, Misiak checked how many
threads were running on his own Windows desktop and found **over 10,000**. A
footnote pushes the number further: it started at **62,000**, dropped to **6,400**
after closing Firefox and VS Code, then climbed back to **13,500** once he reopened
them. His Linux server sat at **8,500**.

None of those threads were doing anything. An idle thread still costs **roughly
30–70KB** of memory just to exist, which means a conservative estimate — 10,000
threads at 50KB each — is **about 500MB** spent holding stacks for code that isn't
running. That's the bill nobody itemizes: every thread pool, every per-connection
worker, every library that spins up a background thread "just in case," paid for
whether or not it ever wakes up.

This is the same arithmetic Dan Kegel named back in 1999 with the C10K problem:
once a server tries to hold ten thousand concurrent connections, one OS thread per
connection stops being a design choice and starts being the bottleneck. The
industry's usual answer has been to shrink the unit of concurrency rather than
remove it outright — green threads, async runtimes, cooperatively-scheduled
futures, all of them trading a full kernel stack for a smaller one. DbgOS takes the
next step and removes the stack-per-unit-of-work idea entirely: an idle actor
instance "has no stack, and no register context to save," only the kernel's own
bookkeeping structures for instances.

## A rule set that makes locks impossible, not just discouraged

DbgOS's answer is the actor model from a **1973 paper by Carl Hewitt, Peter Bishop,
and Richard Steiger** — concurrency built from isolated units that only communicate
by message, never by touching each other's memory. DbgOS enforces it with four
rules, each backed by the loader or the kernel rather than left to discipline:

- **No writable shared segments.** The loader enforces this.
- **No blocking.** None of the kernel or SDK functions provided will ever block.
- **One message per actor instance at a time.** A single actor instance never
  handles more than one message at once.
- **A bounded time window per handler.** The kernel kills any instance that runs
  past its limit.

Put together, these don't just make a locking bug unlikely — they make a lock
pointless. There's nothing to protect, because nothing is ever shared, and nothing
is ever waiting on anything else for longer than its own time budget allows.

## What a module swap actually does

That rule set is also what makes live code replacement safe. The granularity of a
swap in DbgOS is the module — a set of actors. When one is swapped, the kernel
blocks new messages to any instance of an affected actor and simply waits for
handlers already running to finish, because bounded time means that wait is itself
bounded:

```mermaid
sequenceDiagram
    participant Caller
    participant Kernel
    participant Old as Actor (old module)
    participant New as Actor (new module)
    Caller->>Kernel: send message to Actor X
    Kernel->>Old: deliver (handler already running)
    Note over Kernel: swap requested for X's module
    Kernel->>Kernel: block new messages to X's instances
    Old-->>Kernel: handler returns within time limit
    Kernel->>New: swap code, migrate state via Schema
    Kernel->>New: deliver queued message
    New-->>Caller: reply
```

No deadlock risk shows up here because there's nothing to deadlock on — no lock is
ever held waiting for the swap, only a handler that was always going to return on
its own. State crosses the swap through `#[derive(Schema)]` metadata, which uses
"metadata about the nesting of structures to traverse an entire tree and apply
migrations hierarchically." That migration isn't fully automatic: "removed, renamed, and added
fields need to be annotated, and a changed structure may need a hand written
migration," and the system verifies "the metadata exists and is compatible with a
running version before swapping it in." The result, when it goes through: Misiak
says he can change the UI actor and have "every app in the system" pick up the new
version without restarting, and swap out "a graphics driver, storage driver, or an
application all without a reboot."

Here's a sketch of the shape an actor takes under those rules — illustrative, not
DbgOS's literal syntax, which isn't public:

```rust
// Illustrative sketch of an actor under DbgOS's rule set.
struct Counter {
    count: u64,
}

enum CounterMsg {
    Increment,
    Read { reply: ReplyTo<u64> },
}

impl Actor for Counter {
    type Args = ();
    type Msg = CounterMsg;

    fn init(_args: ()) -> Self {
        Counter { count: 0 }
    }

    // Runs to completion inside the kernel's time limit, or gets killed.
    // No other message for this instance runs until this call returns.
    fn handle(&mut self, _cx: &mut Cx<Self>, msg: CounterMsg) {
        match msg {
            CounterMsg::Increment => self.count += 1,
            CounterMsg::Read { reply } => reply.send(self.count),
        }
    }
}
```

## The part you still pay for

Removing preemption doesn't remove CPU-bound work — it just makes it the
programmer's problem again. So far in DbgOS, that's meant rewriting the places
that process large files — "decompression, image loading, and checksums" — as
resumable, cooperative code instead of a thread the scheduler can interrupt, a
style of programming sometimes called "manual stack management" or "stack
ripping." Misiak doesn't pretend otherwise: "the major downside is the fact that
we've essentially re-invented cooperative multitasking, and any cpu-intensive
work has to be restructured so that it can yield and save its state manually,
rather than automatically." He also doesn't oversell the cost: he calls the
places this is needed "small," and the large-buffer processing that does need it
"essentially the easiest things to break into chunks."

His mitigation is `cx.task`, which lets a handler "execute a Rust future with the
response, letting us write async/await style code where the compiler builds the
state machine for us" — ordinary `async` Rust instead of a hand-written one. He
also leans on an angle most OS design posts wouldn't: he gives "the coding agent
the ability to push new modules to the physical machine, and it has the ability to
quickly iterate without losing any of the state."

## Where this actually matters

None of this argues for rewriting your kernel. Misiak's own answer to "should every
OS get rid of threads?" is "definitely not" — most systems don't need the isolation
badly enough to pay the cooperative-scheduling tax. What's worth taking from DbgOS
isn't the kernel, it's the dependency it exposes: your ability to replace a running
component without losing its state is bounded by how entangled that component's
memory is with everything around it. The less shared, writable state a piece of
your system holds, the cheaper it is to swap out from under itself — whether that's
a kernel module or a service behind a load balancer.

## Further reading

- [Tim Misiak — An OS with no threads: The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/)
