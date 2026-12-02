---
name: pick-topic
description: Use when, in conversation, someone wants to find a topic for the next blog post and have it written — "find me a blog topic", "what should I write about next", "research topics and write one", or "write a post" with no topic already decided. Researches candidates, lets the person choose, queues the pick, then runs the guarded pipeline. For "just run today's post" with no topic discussion, use the `blog` skill directly instead.
---

# Pick a Topic, Then Write It

The interactive front door to the daily-post pipeline. Three phases, in order:
discover candidates, let the person choose one, then hand off to the pipeline
that actually writes it.

**Never auto-pick a topic here.** `daily-post` is built to run unattended and
never ask a question — that's correct for a scheduler, wrong for a chat. This
skill exists because a person is on the other end of the conversation this
time, so they get to choose.

## 1. Discover candidates

Check preconditions before touching anything — the pipeline expects a clean
`master`, and step 2 below commits there:

```bash
git status --porcelain   # must be empty
git branch --show-current  # must print master
```

If dirty or on another branch, say so plainly and stop — don't stash or switch
branches on someone else's in-progress work without asking.

Run the **Discover** step of `.claude/skills/web-research/SKILL.md` (section
2) to produce 4-6 candidate topics. Present them as a table (topic, category,
why now, risk) with a recommendation, exactly as that section describes —
then **stop and wait for a reply.** Do not continue into research or writing
in the same turn; the person needs to actually answer before anything is
queued.

## 2. Queue the choice

Once the person names one (by number, title, or a close paraphrase), insert it
at the very top of `_data/topic_queue.yml`'s `topics:` list — above every
other entry, including any other `queued` ones, since
`script/daily_post/queue.py`'s `next_queued()` returns the first `queued`
entry in file order:

```yaml
  - id: <kebab-case-id>
    title: "<title>"
    angle: "<the angle/claim from the candidate table>"
    category: <ai-engineering|databases|distributed-systems|infrastructure|python|software-engineering|web-development>
    tags: [Tag1, Tag2]
    status: queued
```

Grab the pipeline's own lock first, non-blocking — this is the same
`.git/daily-post.lock` `run.sh` holds for an entire run, so this guards against
editing the queue file while a scheduled run has it mid-flight:

```bash
exec 9>.git/daily-post.lock
if ! flock -n 9; then
  echo "A pipeline run is in progress (lock held) — try again in a few minutes."
  exit 1
fi
```

If that prints, say so and stop — don't force past it. Otherwise, with the
lock held, commit and push straight to `master` — queue state is pipeline
bookkeeping and lives on `master`, never a branch, same as the pipeline's own
convention — then release the lock:

```bash
git add _data/topic_queue.yml
git commit -m "queue: add <id> (picked via chat)"
git push origin master
exec 9>&-
```

If the push fails (network, branch protection), say so — the commit stands
locally, but until it reaches `origin` another machine's pipeline run won't
see this pick.

## 3. Write it

Hand off to `.claude/skills/blog/SKILL.md` to run the actual pipeline. Follow
it exactly, including its "After the run" reporting — do not invoke
`daily-post` directly and do not reimplement its stages here. That skill owns
the lock, the preconditions, the exit codes, and explaining the outcome; this
skill's only job was getting the right topic to the top of the queue first.

Because the topic just queued in step 2 is now first in file order, Stage 1 of
the pipeline will pick exactly it (barring a duplicate-check or open-PR
rejection, which `blog`'s own exit-code table already explains).

## Shortcuts

- **Topic already named** ("write about X"): skip step 1, go straight to step
  2 — but confirm the angle and category with the person first, since queuing
  commits to `master` immediately and a wrong angle is wasted research.
- **No research wanted** ("just run today's post", "run the pipeline"): skip
  straight to the `blog` skill. That's what it's for.
