# WeaveLayer: an inference engine built by coding agents

**TL;DR.** An NVIDIA paper (arXiv [2612.03253](https://arxiv.org/abs/2612.03253)) says one engineer directing coding agents, with no line-by-line human review, built a serving framework that beat vLLM and SGLang. The engineer owns direction and architecture. Agents write, review, debug and refactor. Surfaced via an X thread by @rohanpaul_ai, not HuggingFace or Kurate; the numbers below come from that summary and should be checked against the paper.

<div class="dg-title">A model is a flat list of self-contained operators</div>
<div class="dg-sub">The design choice that keeps agent edits local and reviewable by other agents.</div>

```mermaid
flowchart LR
  E["Engineer<br/><small>direction, architecture</small>"] --> A["Coding agents<br/><small>write, debug, refactor</small>"]
  A --> O["Operators<br/><small>flat, self-contained</small>"]
  O --> V["Agent reviewers<br/><small>fresh eyes each change</small>"]
  V -->|changes asked| A
  O --> T["Throughput<br/><small>GB300, DeepSeek-V4.1-Flash</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class E input
  class A,O core
  class V loop
  class T exit
```

<div class="dg-legend">Blue is the human, purple is agent work, amber is the review loop, green is the result.</div>

## Reported results
- Median **+144%** throughput per GPU over official vLLM results at equal per-user speed, and **+70%** over SGLang, on DeepSeek-V4.1-Flash with GB300.
- Fresh agent reviewers asked for changes in 119 of 178 reviews, so the review loop is doing real work.

## Relation to the wiki
- Pairs with Meta FAIR's Mini-Frontier-Lab (best agent reaches expert bar 3.4% pass@1): agents are weak at open-ended research but strong when a human fixes the architecture. See [agent harness engineering](../agentic-systems/agent-harness-engineering.md).
- Touches [GPU kernels](gpu-kernels.md): NVIDIA's own audit (12-11 digest) found about 1 in 17 passing agent-written CUDA kernels unsafe, so "no human review" needs a safety story.
