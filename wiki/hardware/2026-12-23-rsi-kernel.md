# RSI-Kernel: a kernel-writing agent that learns how to search (2612.33075)

**TL;DR.** Coding agents can optimize accelerator kernels (the low-level code that runs on the chip), but each run starts cold. RSI-Kernel adds an outer loop that turns past traces into explicit search rules. The rules transfer to new kernels and cut the cost of escaping a plateau by 6x.

<div class="dg-title">The second loop improves how the agent searches, not the kernel</div>
<div class="dg-sub">Traces from one kernel become written rules for the next.</div>

```mermaid
flowchart LR
  K["Kernel<br/><small>current best version</small>"] --> I["Inner loop<br/><small>agent proposes and tests</small>"]
  E["Evidence map<br/><small>profiles, past failures</small>"] --> I
  I -->|"faster"| B["Promoted kernel<br/><small>passes tests, runs quicker</small>"]
  I -->|"traces"| O["Outer loop<br/><small>distills lessons</small>"]
  O --> P["Search rules<br/><small>explicit, reusable policy</small>"]
  P -->|"guides"| I
  class K,E input
  class I core
  class O,P loop
  class B exit
  linkStyle 2 stroke:#2f9e44,stroke-width:2px
  linkStyle 3,5 stroke:#f08c00,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the agent doing the work, amber is the learning loop, green is the kernel you ship.</div>

## Results
- **Learning cost is counted**: about 16M tokens, charged upfront.
- **QuantMatmul:** +3.01 points over a persistent Codex CLI session, +4.07 over the native /goal mode.
- **Held-out kernel** (fused add-norm-quant): +4.27.
- **Long run:** 500 versions of a 4-bit weight matmul. 15 promotions after version 64, worth +10.19 points. One came after a 94-version plateau, at version 278.
- **KDA kernel:** 1.53x standalone, 1.41 to 1.51x on the full-model core, saving 212.3 ms (33.6%) at batch 16.
- Starting from a learned parent adds only 0.60 points with 10% fewer tokens.

## Gaps
One unnamed accelerator family. One or two replicates per setting. No independent memory-safety audit.

## Relation to prior wiki
- **Adds a method to** [GPT-Ada and Voyager](2026-12-21-gpt-ada-voyager-kernels-chips.md) (12-21, OpenAI's self-reported cut of a $100M hardware bill to $28M). That was a result without a recipe.
- **Needs the check from** the [CUDA kernel safety audit](../inference-efficiency/2026-12-13-cuda-kernel-safety-audit.md) (12-13, 5.9% of test-passing AI kernels had memory or thread bugs).
- Same window: Prime Intellect says agents wrote most custom kernels for [INTELLECT-5-mini](../agentic-systems/2026-12-23-intellect-4-harness-cotraining.md).
- Concept page: [GPU kernels](gpu-kernels.md).

## Research angle
Do the learned rules transfer across chips? If they encode one memory hierarchy, each accelerator needs its own 16M-token lesson.

## Source
[arXiv 2612.33075](https://arxiv.org/abs/2612.33075) · raw: HuggingFace daily papers, `raw/huggingface/2026-12-23-understanding-the-recursive-in-recursive-self-improvement-le.md`
