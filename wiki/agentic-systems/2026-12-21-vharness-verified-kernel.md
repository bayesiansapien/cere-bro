# vHarness: a formally verified kernel for agent harnesses

**TL;DR:** Agent harness bugs (mis-paired tool results, tool calls that keep running after the user cancels) silently burn tokens or modify files. vHarness splits a harness like a microkernel: a small, formally verified per-session kernel owns the control state, and unverified host services do I/O asynchronously. Applied to Pi and DeepSeek Harness, it blocks 52% of their historical bugs for about 1 ms per turn.

<div class="dg-title">The part that must be right is small and proved</div>
<div class="dg-sub">Plugins and UIs stay messy; the control kernel does not.</div>

```mermaid
flowchart LR
  U["Host services<br/><small>UI, plugins, async I/O</small>"] --> K["Verified kernel<br/><small>owns control state</small>"]
  K --> T["Tool launches<br/><small>revoked on cancel</small>"]
  K --> M["Model context<br/><small>results paired correctly</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class U input
  class K core
  class T,M exit
```

<div class="dg-legend">Blue is unverified, purple is the proved kernel, green is what it guarantees.</div>

## Key findings
- Defines "async safety" for harnesses and proves it in Verus with a three-layer argument (interrupt-safe refinement per kernel call, induction over call sequences, composition with a model of the async host).
- veriPi and veriDSH pass all 17,719 upstream tests and block all 63 evaluated failure scenarios. 440 of 846 (52.0%) historical bugs are prevented. Added turn latency about 1 ms (under 0.5% end to end).

## How it relates to the wiki
- Adds a correctness axis to [agent harness engineering](agent-harness-engineering.md), which so far covered cost and self-improvement: Self-Induced Livelock (a harness loop that burned 132M input tokens) is the failure class this targets.

Source: [arXiv 2612.20556](https://arxiv.org/abs/2612.20556) (HuggingFace, 13 upvotes on 12-21)
