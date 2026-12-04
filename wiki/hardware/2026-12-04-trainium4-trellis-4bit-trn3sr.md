---
title: "Amazon silicon after re:Invent: Trainium4's trellis-coded 4-bit, Trn3SR SRAM decode, and the fungibility counter-argument"
date: 2026-12-04
source: Amazon Science (Ron Diamant keynote), SemiAnalysis "The Everything Store Now Sells Annapurna Silicon", X Following feed
tags: [trainium, quantization, sram, decode, disaggregation, hardware-economics]
---

# Amazon silicon after re:Invent

**TL;DR.** Two Amazon disclosures landed in one window. (1) **Trainium4** (2H 2027): 10x Trainium3's compute (the promise was 6x), 5x memory bandwidth, 2x memory capacity, 2x NeuronLink bandwidth, a scale-up domain of 1,000+ chips, microscaled quantization done fully in hardware, and an in-hardware "computed-permutation trellis coding" 4-bit format that AWS says reaches 98% of the theoretical precision limit. AWS's argument: today's 4-bit formats deliver only about 3 effective bits because uniform intervals waste codes on rare tail values; coding weights jointly (a pair of neighbouring weights forms a round cloud, which square grids cover badly) recovers almost all of the 4th bit. Part of the 6x-to-10x gap came from a key circuit made 30% more energy efficient by an agent loop (hundreds of parallel experiments, formal verification as the gate, EDA simulation as the score) in under a week. (2) **Trainium3SR** (SemiAnalysis): an SRAM decode chip with 4 GB of SRAM per package (4 N5 reticle dies, about 1 PF FP4, about 400 TB/s SRAM bandwidth; versus 500 MB on NVIDIA's Groq LP30), no HBM and no CoWoS. Prefill runs on HBM Trainium servers that shard the KV cache by layer and push it over EFA into a CXL DDR5 pool on the Trn3SR sleds. A 128-chip rack holds 512 GB of SRAM, just under a 1T model at FP4 (about 530 GB), so 1T models span two racks. Amazon shows Ergo 1.1T at 2,200 tok/s/user, 5x Trn3 alone, with no context length disclosed.

<div class="dg-title">Prefill on HBM, decode out of SRAM, KV over the network</div>
<div class="dg-sub">The DDR5 pool is the staging area that lets a chip with no HBM hold long caches.</div>

```mermaid
flowchart LR
  Q["Prompt<br/><small>user request</small>"] --> P["Trn3 prefill<br/><small>HBM server</small>"]
  P -->|KV by layer| E["EFA fabric<br/><small>1.6T Nitro v7</small>"]
  E --> D["DDR5 pool<br/><small>CXL staging</small>"]
  D --> S["Trn3SR decode<br/><small>4 GB SRAM each</small>"]
  S -->|global attn| H["Trn3 HBM<br/><small>long-context layers</small>"]
  S --> T["Tokens<br/><small>2,200 tok/s/user</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class Q input
  class P,H core
  class E,D loop
  class S core
  class T exit
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is compute, amber is the network and staging path, green is output.</div>

## Key points
- **UltraEfficient mode** is attention-FFN disaggregation: MoE and sliding-window attention layers stay on Trn3SR; only the roughly 1-in-4 global-attention layers (with long KV) go back to HBM Trn3. Ergo's 3:1 sliding-to-global attention ratio is what makes this split cheap.
- **Supply chain angle:** N5, no CoWoS, no HBM sidesteps the two tightest bottlenecks; DDR5 server DRAM is the remaining constraint.
- **Merchant silicon:** Annapurna now reports to Andy Jassy outside AWS; Trainium3 external sales start next year; SemiAnalysis says Trn3 beats GB300 on performance per dollar on InferenceX.
- **Ergo architecture notes (SemiAnalysis):** ReLU^2 experts (cheaper than SwiGLU, enables activation sparsity and fusion), variance-preserving gated residual on top of Sandwich Norm, per-head QK norm: choices that make low-bit serving easier.

## Counter-signal: fungibility
A widely shared X analysis ([@not_ellington](https://x.com/not_ellington/status/2128615324777906479)) argues NVIDIA shelved Rubin CPX (a prefill GPU with GDDR7, about 2 TB/s vs about 20 TB/s HBM) because specialization's performance-per-dollar gain did not beat the value of being able to move one GPU between training, prefill and decode. Trn3SR is the opposite bet: decode-only silicon. It works for Amazon only if Bedrock decode demand is steady enough to keep SRAM racks full.

## Gaps
- 2,200 tok/s/user has no context length or turn structure. SemiAnalysis itself expects agentic numbers to be "a fair bit lower."
- The 98% precision claim is a weight-format claim; activations and KV are not covered in the captured text.

## Relation to prior wiki
- Continues [SemiAnalysis Trainium3 inference (11-28)](2026-11-28-semianalysis-trainium3-inference.md) and the [12-02 re:Invent roundup](2026-12-02-ironwood-moe-gtc-dc-reinvent.md) (Trainium4 10x headline, Trn3SR first mention).
- **Same coding idea as** [SealKV](../inference-efficiency/2026-12-04-sealkv-sealed-block-kv-quantization.md): trellis-coded quantization in software for the KV cache, in silicon for weights, same week.
- **KV as network payload** again: NVIDIA's KVPortal (12-02) and DeepInfra's prefill/decode split (2-3x per GPU, same window) make the same move.
- Concept pages: [memory-hierarchy](memory-hierarchy.md), [compute-economics](compute-economics.md), [quantization](../inference-efficiency/quantization.md).

**Sources:** [Amazon Science](https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted) · [SemiAnalysis](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) · raw: `raw/labs/2026-12-04-103426-labs.md`, `raw/gmail/2026-12-04-newsletters.md`, `raw/rss/2026-12-04-semianalysis-the-everything-store-now-sells-annapurna-silicon.md`
