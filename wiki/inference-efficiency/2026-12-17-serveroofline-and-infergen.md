# ServeRoofline and InferGen (2026-12-17)

**TL;DR.** Two HF daily papers on the serving side. ServeRoofline ([2612.25078](https://arxiv.org/abs/2612.25078)) predicts time per output token on GPUs you have not measured. InferGen ([2612.18018](https://arxiv.org/abs/2612.18018)) compiles any PyTorch model's training forward pass into incremental inference and lowers it to vLLM, SGLang, Transformers or a native runtime.

<div class="dg-title">InferGen turns the training forward pass into an inference plan</div>
<div class="dg-sub">No hand-written engine support. The compiler derives the state and lowers it to existing engines.</div>

```mermaid
flowchart LR
  M["PyTorch model<br/><small>unchanged training code</small>"] --> A["Operator analysis<br/><small>semantics, dependencies</small>"]
  A --> I["Incremental plan<br/><small>derives KV-like state</small>"]
  I --> V["vLLM or SGLang<br/><small>existing engines</small>"]
  I --> N["Native runtime<br/><small>standalone option</small>"]
  V --> O["Fast inference<br/><small>under 30 s to build</small>"]
  N --> O
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class M input
  class A,I loop
  class V,N core
  class O exit
```

<div class="dg-legend">Blue is your model, amber is the compiler analysis, purple is the target engine, green is the result.</div>

## Key findings
- ServeRoofline: roofline bound error 68.5% median TPOT, learned corrections 11.7 to 12.4% near training data. One short run on the target GPU gives under 7% median error on NVIDIA and 21.7 to 23.3% on AMD MI350X. Public InferenceX-only corrections overestimated latency on about nine of ten small-GPU runs. Released ServeRoofline-Bench (11 GPUs) and the tool.
- InferGen: under 30 seconds to generate inference for nine models, up to 789.1x over compiled full-prefix execution when no engine supports the model, 1.00x native vLLM on average otherwise, 1.09 to 1.18x native SGLang on hybrid LFM2-2.6B.

## Relation to prior wiki
Fits [gpu-kernels](../hardware/gpu-kernels.md) and [compute-economics](../hardware/compute-economics.md). Connects to the 12-16 Async Attention and Infrathon notes on serving-stack speedups.

## Research angle
Does ServeRoofline stay accurate under disaggregated prefill and decode, where batch and cache transfer change the bound?
