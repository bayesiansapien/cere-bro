# Activation Contexts: a second channel from harness to model

**TL;DR.** Agent harnesses can only hand a model text tokens, so they cut: trajectories become summaries, subagents return one answer, retrieval shows a few passages. MIT CSAIL's Activation Contexts (Ngom and Kraska, [arXiv 2612.15697](https://arxiv.org/abs/2612.15697)) adds a second channel. Small trained sub-models turn the information into the frozen LLM's own internal format (input embeddings, hidden-layer residuals, or KV pairs) and write it in directly. The LLM is never fine-tuned. Reported results: 9 to 19x fewer tokens at equal retrieval accuracy, 10x corpus compression on LongHealth at equal accuracy, and 5.6x faster trajectory compaction.

<div class="dg-title">The harness gets a latent channel next to the text channel</div>
<div class="dg-sub">Only the small sub-models are trained. The LLM stays frozen.</div>

```mermaid
flowchart LR
  I["Information<br/><small>docs, trajectories, runs</small>"] --> H["Harness<br/><small>decides what to pass</small>"]
  H -->|kept| T["Text tokens<br/><small>the usual channel</small>"]
  H -->|overflow| S["Sub-models<br/><small>small, trained</small>"]
  S -->|embeddings, residuals, KV| L["Frozen LLM<br/><small>reads latent context</small>"]
  T --> L
  L --> A["Answer<br/><small>fewer tokens used</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class I input
  class H loop
  class T,S,L core
  class A exit
```

<div class="dg-legend">Blue is the source information, amber is the harness decision, purple is the models, green is the result.</div>

## Key results (from abstract and DAIR curator notes)
- Retrieval QA: matches or beats text accuracy with 9 to 19x fewer tokens.
- LongHealth corpus compression: 79.5% (full corpus) at 10x fewer tokens, 81.5% with more training. Cartridges (a trained KV-cache compression baseline) reaches 69% at the same size.
- Resuming a compacted agent trajectory: keeps the full-context information and compacts 5.6x faster than text summaries.
- Subagent synthesis: picks a correct run on 86.6% of mixed DeepMath problems versus about 77% for text synthesis.

## Relation to the wiki
- Extends [KV cache](kv-cache.md) work from "evict or quantize what is stored" to "write compressed state straight into the cache". Close cousin of [parametric context internalization](parametric-context-internalization.md).
- Fits the harness thread in [agent harness engineering](../agentic-systems/agent-harness-engineering.md): the harness stops being only a text editor of context.
- Cross-source: X (omarsar0 thread) and DAIR Academy (Dec 9 pick). Not in HuggingFace or Kurate lists this window.

## Research angle
- Needs one set of sub-models per frozen LLM. How portable are they across model versions?
- Latent KV pairs from a sub-model are opaque. Auditing what the model "saw" gets harder.
- Open: does it beat simply keeping a larger text context plus prefix caching on total cost?

Source: [arXiv](https://arxiv.org/abs/2612.15697) · [DAIR Academy](https://academy.dair.ai/papers/harness-model-co-design-at-the-architectural-level-via-programmable-latent-conte-2612.15697) · X thread by @omarsar0.
