# Frames: your cache hit rate is lying to you about cost

**TL;DR:** Nine in ten prompt tokens came from cache, yet more than half the input money went on rewriting it. Model providers keep the start of your prompt cached (the saved KV state, so it is not recomputed). Reading it is cheap. Writing it costs more than a normal token. The authors logged 206,753 calls from one developer's production agent workspace.

<div class="dg-title">A high hit rate can hide most of the bill</div>
<div class="dg-sub">One changed byte early in the prompt turns everything after it into a paid rewrite.</div>

```mermaid
flowchart LR
  S["Prompt prefix<br/><small>rules, tools, history</small>"] --> C["Cache match<br/><small>from the first byte</small>"]
  C -->|same bytes| R["Cheap read<br/><small>0.05 to 0.1x</small>"]
  C -->|one change| W["Rewrite<br/><small>1.25x or more</small>"]
  F["Frame file<br/><small>fixed, versioned prefix</small>"] --> S
  W --> L["Cost ledger<br/><small>names each cause</small>"]
  L --> F
  class S input
  class C,F loop
  class R exit
  class W err
  class L core
  linkStyle 1 stroke:#2f9e44,stroke-width:2px
  linkStyle 2 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the prompt, amber is the matching and control step, green is cheap, red is the paid rewrite.</div>

## Source
[Paper](https://arxiv.org/abs/2612.25352) · Google, arXiv 2612.25352, via X
Raw capture: `raw/twitter/feed/2026-12-21-morning-ranked.json` (local)

## Problem
Dashboards show hit rate. Hit rate looked healthy at 89.9%. Cache writes were only 9.3% of prompt tokens but 54 to 68% of input spend.

## Approach
A Frame is a named, versioned prompt prefix that stays identical byte for byte. It comes with a sharing and lifetime rule, a ledger that records why each rewrite happened, and a replay test that prices a rule change on recorded traffic first.

## Findings
- 59% of cache-write money came from rewriting a cache that was still alive. Expiry while idle was only 15%.
- Five harness fixes cut weekly cache-write spend by 23% in replay.
- A project Frame raised first-call cache reads from 16.3% to 72.9% and cut that call's input cost by 61%.
- Two obvious fixes lost money: keep-alive pings, and a 1-hour lifetime on chat threads (31% more write spend).

## Limits
One workspace from one heavy user. The live Frame tests cover 34 threads. Prices follow one provider's write and read multipliers.

## Why it matters
Agent teams should track avoidable rewrites, not hit rate. Prompt layout becomes a cost feature: stable content first, anything that changes mid-thread last.

## Relation to prior pages
Extends [Prefix-Cache Thrashing](2026-12-19-prefix-cache-thrashing.md) (12-19: agent servers drop to near-zero cache hits when live sessions outgrow capacity). That paper was the server's side of cache reuse; this is the customer's bill. It also sits with SkillZip Pro Max ([KV cache](kv-cache.md)), which compresses agent skill files only when the saving beats the cache rewrite.
