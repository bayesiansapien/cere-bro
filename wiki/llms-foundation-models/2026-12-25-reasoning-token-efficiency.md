# Is AI Becoming an Expert Reasoner? Reasoning token efficiency over time

**TL;DR:** The paper measures tokens per correct solution against the shortest published human solution, across 15 frontier models.

<div class="dg-title">Models now reach the answer in far fewer tokens</div>
<div class="dg-sub">The yardstick is the shortest published human solution to the same problem.</div>

```mermaid
flowchart LR
  P["Contest problem<br/><small>40 AIME and HMMT</small>"] --> M["Model trace<br/><small>tokens per correct answer</small>"]
  H["Human proof<br/><small>shortest published</small>"] --> E["Excess length<br/><small>model minus human</small>"]
  M --> E
  E --> Q["Falls each quarter<br/><small>22 to 45 percent</small>"]
  class P,H input
  class M core
  class E loop
  class Q exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the problem and yardstick, purple is the model, amber is the gap measured, green is the trend.</div>

## Key findings

- Tokens per correct solution fell 8.5x from o1 to GPT-6-Astra and 4.8x from Opus 4.5 to Fable 5.1, with accuracy up.
- Excess length over the human solution falls 22.3 to 32.6% per quarter for OpenAI and 31.7 to 45.4% for Anthropic.
- In open-weight matched pairs, larger models search less, while post-training compresses prose.

## Gaps

40 competition problems. Proprietary reasoning traces are hidden.

## Relation to prior work

Complements test-time compute allocation work: the budget needed per problem is shrinking.

Concept page: [test-time-compute-allocation](../inference-efficiency/test-time-compute-allocation.md)

Source: [link](https://arxiv.org/abs/2612.35831). Raw: `raw/twitter/feed/`
