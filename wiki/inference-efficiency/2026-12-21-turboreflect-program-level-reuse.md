# TurboReflect: serve a reflection loop as one program, not three requests

**TL;DR:** Agentic reflection (generate, critique, refine over one shared context) sends each stage to the inference engine as a separate request, so the shared context is prefilled again and again. TurboReflect treats the whole loop as one unit: later stages resume from the earlier stage's KV cache, the cache is quantized to fit more contexts, and stages are placed where their context already lives. It reports up to 3.1x lower cost and 5.2x lower decode latency than vLLM, with task quality unchanged.

<div class="dg-title">One reflection loop, one cache, no repeated prefill</div>
<div class="dg-sub">The engine stops seeing three strangers and starts seeing one program.</div>

```mermaid
flowchart LR
  G["Generate<br/><small>first draft, builds cache</small>"] --> F["Feedback<br/><small>resumes same KV cache</small>"]
  F --> R["Refine<br/><small>resumes same KV cache</small>"]
  Q["KV quantization<br/><small>more contexts stay resident</small>"] --> G
  P["Locality-aware P/D<br/><small>run where context lives</small>"] --> F
  S["Adaptive draft length<br/><small>from measured verify time</small>"] --> R
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  class G,F,R core
  class Q,P,S loop
```

<div class="dg-legend">Purple is the reflection loop, amber is each system trick that keeps the cache hot.</div>

## Key findings
- Program-level context reuse: each later stage continues from its predecessor's KV cache in place instead of re-prefilling the shared context.
- KV cache quantization fits more resident contexts; locality-aware prefill/decode disaggregation sends a stage to the instance that already holds its context, within a relative decode-latency budget.
- Speculative decoding on top of a quantized cache has a hidden cost: verification time over the long shared context can cancel the gain, so draft length is set from verification times measured on the deployment.
- On an internal agentic benchmark (LongBench-Internal), across four models spanning latent, grouped-query and hybrid attention: up to 3.1x cost and 5.2x decode latency reduction versus vLLM, and up to 2.7x cost reduction even against vLLM with its own speculative decoding, KV quantization and P/D disaggregation enabled.

## How it relates to the wiki
- Extends [KV cache](kv-cache.md) work on cache reuse: [Frames](2026-12-21-frames-prompt-cache-cost.md) priced cache writes from the caller's side; TurboReflect removes the rewrites from the server's side.
- Pairs with [speculative decoding](speculative-decoding.md): shows the draft-length choice depends on deployment-measured verification time.
- Related agent-memory pressure: [agentic inference storage tier](2026-12-21-agentic-inference-storage-tier.md).

**Research angle:** the benchmark is internal and offline-batched. Open question: does program-level reuse survive online arrival with mixed traffic, where cache residency competes across tenants?

Source: [HuggingFace paper page](https://huggingface.co/papers/2612.27680) · raw: `raw/huggingface/2026-12-21-turboreflect-infrastructure-optimization-for-efficient-agent.md`
