---
title: "Why Claude's Prompt Cache Costs More Than GPT's for the Exact Same Pause"
description: "Anthropic's default cache TTL is 5 minutes, OpenAI's is 30. Requesty's production traffic shows what that 25-minute gap actually costs — and how to close it."
tags:
    - LLM
    - AI Agents
    - Performance
categories:
    - ai-engineering
header:
    overlay_image: /assets/images/claude-prompt-cache-pause-tax/banner.webp
    overlay_filter: 0.5
    teaser: /assets/images/claude-prompt-cache-pause-tax/teaser.webp
toc: true
toc_sticky: true
---

You step away from your coding agent for ten minutes — a meeting, a coffee, a code review you owe someone. You come back, send the next message, and the response takes noticeably longer and costs noticeably more. Nothing about your prompt changed. The only thing that happened is time.

If that agent was running on GPT, the same ten-minute gap would have cost you almost nothing. Requesty, a company that runs an LLM gateway and watches the billing counters for a living, measured this across 30 days of real coding-agent traffic — Claude Code, OpenCode, Codex, Pi, and Kilo — from October 24 to November 22, 2026. For pauses between five and thirty minutes, Claude Sonnet 5.5 missed its prompt cache 81.2% of the time. GPT-6.1 Sol missed it 2.3% of the time. Across the full 30 days, rebuilding prompt caches ate 23.1% of the total Claude bill and 9.3% of the total GPT bill. Same tools, same pauses, same kind of prompt — a 2.5x difference in how much of your bill goes to paying for the model to re-read things it already read.

This isn't a pricing gap. It's a clock.

## The cache is a lease, not a fact

Anthropic's prompt caching docs are specific about what "cached" means: it is not a durable fact about your prompt, it's a lease with an expiration timer. "By default, the cache has a 5-minute lifetime. The cache is refreshed for no additional cost each time the cached content is used." Five minutes, measured "from the start of the request that writes or reads the cache entry, not from the end of its response." Every request that touches the cache resets the countdown — but if nothing touches it for five minutes, the lease is up, and the next request pays full price to rebuild it.

OpenAI's newer models (GPT-5.6 and later) run the identical mechanism with a longer lease. `prompt_cache_options.ttl` defaults to `"30m"`, and a read inside that window "refreshes coverage to at least 30 minutes after that read" without restarting any bigger clock or charging another write. Same idea — cache, read, refresh, expire — just a 6x longer default window before it expires.

Both providers charge nearly the same multipliers for the privilege. Anthropic bills a cache write at 1.25x the base input price and a cache read at 0.1x (down to 0.05x or 0.025x on some current models); OpenAI's GPT-5.6 write is also 1.25x, and OpenAI's own docs describe cache hits generally as "discounted up to 95%." The economics per cache hit are close to a wash. The gap Requesty measured isn't coming from the discount rate. It's coming from how often each provider's window is still open when your next request arrives.

Requesty's own hit-rate chart makes the mechanism visible as a cliff, not a slope: on the Anthropic API, the full-hit rate sits at 98.4% for requests that land between 4:45 and 5:00 after the last touch, then falls to 6.5% for requests landing at 5:15 to 5:30. Fifteen minutes either side of the five-minute mark, and you've gone from "basically always cached" to "basically never cached." Vertex's Claude endpoint shows the same shape (92.2% down to 5.0%). Requesty's published chart doesn't break out an equivalent curve for GPT, but the bill-share numbers above tell you what you need to know: whatever shape GPT's cliff takes, it sits far enough past thirty minutes that almost none of a normal pause distribution reaches it.

## Why a human-shaped pause hits one provider and not the other

Think about what actually produces a pause in a coding-agent session: you're reading a diff, writing a commit message, answering a Slack message, waiting on a CI run. None of those take thirty seconds. Most of them comfortably clear five minutes and just as comfortably stay under thirty. That band — five to thirty minutes — is exactly where Requesty's numbers show the 81.2%-vs-2.3% gap, because it's the band where Claude's window has already closed and GPT's hasn't opened its own closing yet.

Past thirty minutes, the advantage mostly disappears: "both families lose roughly the same share of the bill (7.8% on Claude, 8.5% on GPT)" — once a pause outlasts *both* TTLs, it doesn't matter whose window was bigger. The entire 2.5x gap in Requesty's data lives in the specific range of human attention spans that one provider's default accommodates and the other doesn't.

## The fix that works, and the one that looks like a fix but isn't

Anthropic does let you opt into a longer lease. Setting `ttl: "1h"` in `cache_control` buys an hour instead of five minutes — at 2x the base input price for the write instead of 1.25x. If your actual pause pattern clusters in that 5–60 minute band, that's a legitimate trade: pay more per write, pay far less often.

But there's a trap here that Requesty's live testing caught and the docs partially explain. The TTL that applies to a cache entry is decided when it's *written*, not when you later read it — "a request that reads an entry cached with a 5-minute TTL restarts its 5-minute lifetime, even if the request now sets `"ttl": "1h"`." Switch to the 1-hour option mid-session, after a 5-minute entry already exists, and you don't get a longer lease on your existing cache. Requesty's test showed the request "read 0 tokens and rewrote the entire prompt at 2.0x" — the worst of both worlds, a full rebuild at the more expensive rate. The 1-hour TTL only pays off if you set it from the *first* request of the session, before any 5-minute entry gets written. Flip it on partway through and you've paid the surcharge for nothing.

The other fix doesn't touch the TTL at all — it just makes sure the clock never runs out. A keep-alive ping replays the last request with `max_tokens: 0` on a timer shorter than the TTL, so the cache gets "used" (and refreshed) before it would otherwise expire:

```python
import time
import threading

KEEP_ALIVE_INTERVAL_S = 240  # stay under the 5-minute TTL

def keep_cache_warm(client, cached_request_kwargs, stop_event):
    """Replay the last request with max_tokens=0 to refresh the cache lease."""
    while not stop_event.wait(KEEP_ALIVE_INTERVAL_S):
        client.messages.create(
            **cached_request_kwargs,
            max_tokens=0,  # touches and refreshes the cache lease, generates nothing
        )

stop_event = threading.Event()
pinger = threading.Thread(
    target=keep_cache_warm,
    args=(client, last_request_kwargs, stop_event),
    daemon=True,
)
pinger.start()
# ... user goes to lunch, pinger keeps the lease alive ...
stop_event.set()
```

Requesty reports this approach saved roughly 8–9% net off the Claude coding bill in their replay of real traffic — real savings, but not free: a ping sent after the session has actually ended is pure waste, and the technique doesn't apply when `thinking.type` is `"enabled"` or when you're using Message Batches. You're trading a small, constant background cost for avoiding a large, occasional one, and that trade only works if you stop pinging when the human actually leaves for the day.

## Key takeaways

- A prompt cache's TTL is a lease that resets on use and expires on silence — not a fact that sticks once established. Anthropic's default is 5 minutes; OpenAI's (GPT-5.6+) is 30.
- The two providers' per-token cache pricing is close enough that it isn't the source of Requesty's measured gap. The gap is the TTL difference landing squarely inside the length of a normal human pause.
- If your workload has pauses in the 5–60 minute range, set Claude's 1-hour `ttl` from the *first* request of the session — switching mid-session on an already-warm 5-minute entry gets you a full rebuild at the higher rate, not a longer lease.
- A keep-alive ping is a legitimate, measured fix, but it's a liability left running after the human has actually gone — gate it on real activity, not a fixed duration.

## Further reading

- [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI: Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Requesty: Claude's 5-minute prompt cache vs GPT's 30-minute cache — the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)
