# Local engines: openset-llm (ternary on CPU) and decodrs (PTX on consumer GPUs)

**Sources:** [openset-llm](https://github.com/opensetlabs/openset-llm) · [decodrs](https://github.com/lingster/decodrs) (via X feed)

**TL;DR.** Two projects write kernels for one format and chip. openset-llm runs a 5.95 GB ternary Qwen3.8-27B at about 19.7 tok/s on 8 vCPUs. Like-for-like plain decode is 2.20x (Ice Lake) and 1.89x (Zen 4); the larger 4.2x compares drafting against plain decoding. decodrs reports 155.7 versus 110.3 tok/s over llama.cpp on Qwen4-35B-A3B (RTX 3090, provisional).

<div class="dg-title">The engine is now written around one weight format and one chip</div>
<div class="dg-sub">Both projects replace general runtimes with kernels built for a specific target.</div>

```mermaid
flowchart LR
  W["Small weights<br/><small>ternary or 4-bit GGUF</small>"] --> K["Custom kernels<br/><small>AVX-512 or raw PTX</small>"]
  K --> S["Drafting<br/><small>guess then verify</small>"]
  S --> O["Local server<br/><small>OpenAI-compatible API</small>"]
  K --> G["Plain decode<br/><small>like-for-like speed check</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class W input
  class K core
  class S,G loop
  class O exit
```

<div class="dg-legend">Blue is the compressed model, purple the new code, amber the speed steps, green the product.</div>

## Key claims (all author-measured)
- openset-llm quality: GSM8K 39/40 on a 40-item slice, coding pass@1 83.1% on 160 problems.
- decodrs: Qwen3-0.6B at 64 concurrent requests, 5,906 tok/s versus vLLM 5,072. Seven-agent shared-prefix test, 52.8 s versus 130.0 s.

## How it relates to prior wiki pages
- Follows [ternary Bonsai](2026-11-26-efficiency-shorts-ternary-bonsai-micromachines.md), which lacked a linked eval.
- Concept pages: [quantization](quantization.md), [speculative decoding](speculative-decoding.md), [GPU kernels](../hardware/gpu-kernels.md).

## Gaps
No independent benchmark. decodrs's README contradicts itself on multi-request support. openset-llm's fast path needs AVX-512 VNNI and VBMI.
