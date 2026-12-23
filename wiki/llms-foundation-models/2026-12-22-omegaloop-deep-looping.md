# OmegaLoop: make extra loops pay for themselves (2612.35519)

**TL;DR.** Looped transformers reuse the same layers several times to get depth without more parameters. Controlled studies show gains from extra loops fade fast while decode latency grows about linearly with loop depth. OmegaLoop is a training recipe that makes each loop reliably better and then spends the early loops as a speculative-decoding verifier. Validated only on a small MoE (4.8B total, 0.46B active, 100B tokens).

<div class="dg-title">Shallow loops verify, deep loops refine</div>
<div class="dg-sub">The intermediate states that training makes useful are reused to speed up decoding.</div>

```mermaid
flowchart LR
  T["Token state<br/><small>input hidden state</small>"] --> L1["Loop 1<br/><small>shallow, cheap pass</small>"]
  L1 -->|"cross-loop residual"| L2["Loop 2..N<br/><small>progressive refinement</small>"]
  L1 --> V["Early verifier<br/><small>checks drafted tokens</small>"]
  L2 --> O["Final token<br/><small>deepest loop</small>"]
  V --> D["Draft guide<br/><small>aggressive spec decoding</small>"]
  D --> L2
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class L1,L2 core
  class V,D loop
  class O exit
```

<div class="dg-legend">Blue is input, purple is a loop pass, amber is the verify and draft logic, green is the output.</div>

## Mechanism
- **Cross-Loop Residual (CLR):** an identity residual stream carried across loops, so each loop adds a refinement instead of recomputing.
- **Stochastic Loop Training:** supervision at every loop depth within each batch, pushing accuracy to rise monotonically with depth.
- **Aggressive Speculative Decoding:** shallow loops act as early verifiers that guide later drafting.
- **Shift-Residual Parallel decoding:** token shifting (from the Parallel Loop Transformer) keeps parallel efficiency while matching sequential-looping quality.

## Relation to the wiki
- Extends [looped transformers](looped-transformers.md) and the 10-09 [DLoop](../inference-efficiency/2026-10-09-dloop-looped-speculative-decoding.md) result that loops can double as a speculative-decoding structure. OmegaLoop makes it a training recipe.
- The Information (12-22) argues OpenAI's gated GPT-Ada is probably the best example of loop transformers in production. OmegaLoop is the open-literature version of the same bet: depth as a compute dial.
- Companion read: Maarten Grootendorst's visual guide to looped transformers (RSS 12-22).

## Research angle
- Only one small MoE and 100B tokens. Whether CLR holds at frontier scale and with long reasoning traces is open.
- Efficiency claims are about latency per loop. A matched-FLOP comparison against a plain deeper model is the missing control.

Source: [HuggingFace](https://huggingface.co/papers/2612.35519) · [arXiv](https://arxiv.org/abs/2612.35519) · raw: `raw/huggingface/2026-12-22-omegaloop-towards-scalable-deep-looping-in-language-models.md`
