# Inference Routing (Eric Zhang): a systems map of cache-aware LLM serving

**Sources:** [Inference Routing](https://ss.ekzhang.com/p/inference-routing) (dated 2026-12-05, via X feed) · [Baseten talk, Inference Engineering for Coding Agents](https://youtube.com/watch?v=u-Gy1PQ4dYw)

**TL;DR.** A review essay on pooling a GPU fleet. Prefill (reading the prompt) queues under bursts. Decode (writing tokens) is elastic through continuous batching. For agent traffic, 95-99% of input tokens are cached, so routing to the engine that holds the cache, and staying there until it saturates, is a main cost lever. No new experiments.

<div class="dg-title">The router's job is to keep the cache warm without piling up one engine</div>
<div class="dg-sub">Prompt reading and token writing have different limits, so they can be split.</div>

```mermaid
flowchart LR
  Q["Request<br/><small>long prompt, mostly repeated</small>"] --> R["Router<br/><small>cache match plus load</small>"]
  R -->|sticky| P["Prefill pool<br/><small>reads new tokens</small>"]
  C["KV cache tiers<br/><small>GPU memory, then SSD</small>"] --> P
  P --> D["Decode pool<br/><small>writes tokens in batches</small>"]
  D --> O["Answer<br/><small>fast first token</small>"]
  R -.->|saturated| X["Cache miss<br/><small>recompute on another engine</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class Q,C input
  class R loop
  class P,D core
  class O exit
  class X err
  linkStyle 5 stroke:#e03131,stroke-width:2px
```

<div class="dg-legend">Blue is the request and stored cache, amber the routing choice, purple the GPU pools, green the result, red the costly miss.</div>

## Key claims
- Coding-agent requests average about 128K tokens of context.
- Cited vLLM result: NVMe-backed KV cache moved hit rate 93% to 96%, roughly halving prefill compute. A fall from 95% to 90% doubles uncached input tokens.
- Power of two choices keeps load far tighter than random assignment (author's arithmetic: 48-51 versus 37-64 requests per engine).
- Covers prefill/decode disaggregation, parallelism for large MoE models, global routing with a network-cost term, quantized formats, and speculative decoding (about 1.5-4x).

## How it relates to prior wiki pages
- Complements [AutoCache](../inference-efficiency/2026-12-04-autocache-agentic-prefix-cache-compression.md), which compresses the shared-prefix cache that routing tries to reuse.
- Complements [Together Compiler](../inference-efficiency/2026-11-05-agents-optimize-inference-together-compiler-specpilot.md), which adapts the engine to traffic where this essay adapts placement.
- Concept pages: [LLM routing](llm-routing.md), [KV cache](../inference-efficiency/kv-cache.md).

## Gaps
Most figures are second-hand or idealized, one reused chart is a projection, and cross-region capacity scaling is called an open question.
