# AI-written CUDA kernels that pass tests can still be unsafe

**TL;DR:** NVIDIA researchers had 8 models write CUDA kernels (the small GPU programs that do the heavy math), then re-audited the ones that passed their tests. Of 2,876 passing kernels, 170 (5.9%) had a confirmed memory or thread-safety bug. 76 of those still returned the right answer on the input that triggered the bug. Source: X thread summary of the paper (social-only, paper link not captured). Raw: `raw/twitter/feed/2026-12-13-morning-ranked.json`.

<div class="dg-title">A green test is not a safe kernel</div>
<div class="dg-sub">Adding a safety check inside the optimization loop is what removed most unsafe kernels.</div>

```mermaid
flowchart LR
  M["Model<br/><small>writes CUDA kernel</small>"] --> T["Tests<br/><small>check the answer</small>"]
  T --> A["Safety audit<br/><small>memory, threads</small>"]
  A -->|unsafe| F["Rewrite<br/><small>fed back to model</small>"]
  A -->|safe| S["Ship<br/><small>kernel kept</small>"]
  F --> M
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class M core
  class T input
  class A loop
  class F err
  class S exit
```

<div class="dg-legend">Blue is the usual test, amber is the added audit, purple is the model, red is the rewrite path, green is a kept kernel.</div>

## Key findings
- 86 of the 170 unsafe kernels broke only on inputs the tests never tried. A production framework's top 12 kernels included 2 unsafe ones.
- Bugs were classic: reads past a buffer, reads of unwritten memory, two threads writing the same data. On a GPU an out-of-bounds read rarely crashes, so tests stay green.
- Example: a Gemini 3.1 Pro attention kernel passed every published test, then crashed on all 18 Qwen3-8B prompts between 8,193 and 32,768 tokens from a 32-bit index overflow.
- Telling the model "be safe" changed nothing (2.5% still unsafe). Self-review caught about a third of real bugs and flagged about a third of clean kernels.
- Spelling out legal input sizes and memory layouts cut violations beyond tested inputs from 2.7% to 1.1%. Safety checks in every optimization round cut GPT-6 Sol's unsafe final kernels from 17 to 2 of 157, at a 14% speed cost.

## Wiki links
Extends [GPU kernels](../hardware/gpu-kernels.md) and the KernelGen claim in [GPT-6.3 Astra](../ai-industry/2026-12-12-gpt-6-3-astra.md) (persistent mode helped write kernels, no independent check). Contrast with [WeaveLayer](../hardware/2026-12-12-weavelayer-agent-built-inference.md), where agents wrote a whole serving stack without line-by-line review: this audit says that style needs a machine safety gate.

**Research angle:** can a cheap static or sanitizer pass replace the 14% speed tax? Does the unsafe rate rise as agents optimize harder?
