---
title: "Ironwood trains DeepSeek-V3 on 8K chips; GTC DC and re:Invent: Vera Rubin at 1,000 racks a month, Trainium3 systems, Groq 3 LPX"
date: 2026-12-02
source: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/
source2: https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/
raw: ../../raw/labs/2026-12-02-173110-labs.md
tags: [tpu, moe-training, gpu-hardware, inference-hardware, compute-infrastructure]
signal: AI lab watcher (Google Developers, NVIDIA blogs), The Information, The Decoder, The Semiconductor Newsletter
---

# Ironwood MoE training, GTC DC and re:Invent hardware

**TL;DR.** Google published Part 1 of its Ironwood MoE training benchmark: DeepSeek-V3 671B trained to target loss on **8,192 chips**, 56% EMFU (effective model FLOPs utilization) at 2,048 chips, convergence scaling efficiency **96% from 2K to 4K** and **74% from 2K to 8K**. The layout is FSDP plus expert parallelism, with EP done as all-gather plus reduce-scatter instead of all-to-all; tensor and pipeline parallelism were ruled out. One week of tuning (FP8 recipe, Pallas grouped-matmul v2, token-sort kernels, token chunking with dropless fallback) raised per-chip throughput 1.56-1.82x (2,057 to 3,736 tok/s/chip at 2K chips). The 8K loss comes from a small per-device batch that leaves the EP reduce-scatter exposed; Part 2 promises a batch-split schedule. At NVIDIA's GTC Washington DC, Ian Buck said Vera Rubin ships 1,000+ racks a month and makes 10x more tokens per MW than Grace Blackwell. AWS made P7 Vera Rubin generally available (2.3x the GPU compute of P6e-GB300) and unveiled a Trainium3 system pairing Trainium3 with a new AWS chip for faster responses.

<div class="dg-title">At 8K chips, the batch per chip becomes the bottleneck</div>
<div class="dg-sub">Expert parallelism without all-to-all scales well until per-device batch shrinks.</div>

```mermaid
flowchart LR
  M["DeepSeek-V3<br/><small>671B MoE</small>"] --> F["FSDP<br/><small>shards weights</small>"]
  M --> EP["Expert parallel<br/><small>all-gather + reduce-scatter</small>"]
  F --> K["Pallas kernels<br/><small>GMM v2, token sort</small>"]
  EP --> K
  K -->|2K to 4K| G["96% efficiency<br/><small>near linear</small>"]
  K -->|2K to 8K| B["74% efficiency<br/><small>exposed reduce-scatter</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class M input
  class F,EP,K core
  class G exit
  class B err
  linkStyle 4 stroke:#2f9e44,stroke-width:2px
  linkStyle 5 stroke:#e03131,stroke-width:2px
```

<div class="dg-legend">Purple is the parallelism and kernels, green the efficient regime, red where communication stops hiding.</div>

## Details
- **Ironwood chip:** 4,614 TFLOP/s FP8, 192 GiB HBM at 7.38 TB/s, pods up to 9,216 chips, 1.2 TB/s ICI per chip.
- **NVIDIA GTC DC (12-01):** Vera Rubin from first rack to customers in one month; DSX POD (7 racks) running 14 days after delivery vs ~6 months typical; Dynamo now splits disaggregated inference across Cerebras and NVIDIA systems; Kyber Galaxy, an orbital NVL72 with SpaceX, targets 2027 at up to 3.6 EF NVFP4 per satellite (lenders balk at orbital collateral, per The Decoder). Token consumption "up more than 35x this year."
- **Groq 3 LPX:** 256 LPUs per rack, 128GB on-chip SRAM, compiler-scheduled deterministic execution, P95 within 2% of median. Gemma 4 31B decision calls 11x lower median and 26x lower P95 latency than 2x RTX PRO 6000 (~600ms to ~50ms); 3,431 tok/s single-user decode at 100K context.
- **AWS:** P7-VeraRubin GA; 2M more NVIDIA GPUs on AWS planned for 2027-28; SageMaker HyperPod Inference supports Dynamo (KV-cache management, disaggregated serving). Amazon will sell Trainium to outside buyers by late 2027 (Pinterest, Uber, Nasdaq lined up). Amazon acquired Decart ($7.5B) for software that optimizes models on non-NVIDIA chips.
- **Supply chain (Semiconductor Newsletter, week 48):** TSMC evaluating a $22.6B advanced-logic fab in Texas; South Korean chip exports up 294.4% to a record $38.5B in November; Dell reports a $132.3B AI server backlog; Applied Optoelectronics $2.2B optical deal; Canon re-enters ArF dry lithography after 24 years; US proposes Section 301 tariffs across 14 economies.
- **Countersignal:** The Information reports server makers scrambling to offload inventory and multiyear GPU rental rates falling sharply (a possible 2027 chip glut).

## Relation to prior wiki
- Ironwood's all-gather/reduce-scatter EP mirrors the Trainium3 InferenceX finding (11-28): each platform shapes MoE communication around what its interconnect does well rather than defaulting to all-to-all. See [compute-economics](compute-economics.md).
- Groq 3 LPX for **decision models** links to the 11-12 to 11-26 decision-model routing wave in [llm-routing](../ai-routing/llm-routing.md): the router's latency is now a hardware product category.
- A chip glut would test the 11-28 Looking Ahead bet on decode-tier pricing tied to bandwidth.

See [memory-hierarchy](memory-hierarchy.md), [gpu-kernels](gpu-kernels.md).
