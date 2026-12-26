# Self-improving harnesses: RSIBench and RSI-Galaxy

**Date:** 2026-12-25 · **Source:** [arXiv 2612.41450](https://arxiv.org/abs/2612.41450), [arXiv 2612.41368](https://arxiv.org/abs/2612.41368) · **Raw:** `raw/huggingface/2026-12-25-rsibench-can-ai-agents-improve-their-own-harnesses.md`

**TL;DR.** Agents can raise scores by editing their own harness, but transfer to unseen tasks depends heavily on the model. RSI-Galaxy scales the edits and then distills the passing traces into a smaller model.

<div class="dg-title">A harness edit survives only if training score rises</div>
<div class="dg-sub">The honest test is the held-out tasks at the end.</div>

```mermaid
flowchart LR
  T["Task traces<br/><small>what failed</small>"] --> E["Agent edits harness<br/><small>weights stay fixed</small>"]
  E --> G["Gate<br/><small>better on training?</small>"]
  G -->|next round| T
  G --> H["Held-out test<br/><small>does it transfer?</small>"]
  H -->|sometimes| X["Overfit<br/><small>held-out score drops</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class T input
  class E core
  class G loop
  class H exit
  class X err
```

<div class="dg-legend">Blue is evidence, purple is the editor, amber is the gate, green is the real test, red is the failure.</div>

## Key claims

- RSIBench: Claude Opus 5 gains 8.33 points on held-out tasks; GPT-5.5 gains 0.55 overall and loses 8.33 on held-out Science tasks.
- RSI-Galaxy: +4.79 to +6.33 points at test time on DeepSeek-V4.1-Flash-1017.
- Training-pool coverage 52.4% to 79.5%, against 47.8% for retrying a static harness four times.
- Distilled into Qwen3.6-27B: average 64.93 against 56.55.

## Relation to prior work

Extends the [harness engineering page](agent-harness-engineering.md). Held-out evaluation is the new bar.

## Links

[Agent harness engineering](agent-harness-engineering.md)
