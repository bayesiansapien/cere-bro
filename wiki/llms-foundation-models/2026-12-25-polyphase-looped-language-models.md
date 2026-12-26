# Polyphase Looped Language Models

**TL;DR:** Looped models repeat one block of layers so the hidden state settles before decoding. That state is a single guess. Polyphase models compute K states around it in one pass and average their next-token distributions.

<div class="dg-title">A loop that keeps K guesses, not one</div>
<div class="dg-sub">The extra states run side by side in one pass, and their predictions are averaged.</div>

```mermaid
flowchart LR
  X["Context<br/><small>tokens so far</small>"] --> L["Looped block<br/><small>same layers, repeated</small>"]
  L --> P["Phases<br/><small>K nearby states</small>"]
  P --> H["K predictions<br/><small>next-token odds each</small>"]
  H --> A["Average<br/><small>train and decode on it</small>"]
  class X input
  class L core
  class P loop
  class H core
  class A exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is model computation, amber is the sampling step, green is the output.</div>

## Key findings

- From 140M to 1.3B parameters: lower validation loss and higher LAMBADA than Parcae at equal parameters and tokens.
- Stable training without the tricks earlier looped models needed.
- Reaches Parcae's final loss with fewer tokens and generates faster.
- Solves more GSM8K and MATH-500 problems after post-training at 370M and above.

## Gaps

Nothing above 1.3B parameters.

## Relation to prior work

Adds a second axis to [loop count as a dial](2026-12-23-loop-count-as-compute-dial.md): width of the latent guess, not only depth.

Concept page: [looped-transformers](looped-transformers.md)

Source: [link](https://arxiv.org/abs/2612.39608). Raw: `raw/huggingface/2026-12-24-polyphase-looped-language-models.md`
