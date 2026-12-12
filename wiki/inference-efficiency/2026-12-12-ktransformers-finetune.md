# KTransformers-FineTune: let the CPU compute, do not just offload to it

**TL;DR.** KT-FT fine-tunes trillion-parameter Mixture-of-Experts (MoE) models on a local box by putting the host CPU to work on expert math instead of using it as a parking lot for weights. It reports 4.0 to 16.1x the throughput of offloading systems, 128K-token contexts without out-of-memory errors, and a 671B DeepSeek fine-tune at 2K context in BF16 with about 10 GB of GPU VRAM. Source: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.13730), arXiv 2612.13730. Raw: `raw/huggingface/2026-12-11-ktransformers-finetune-beyond-offload-with-layout-aware-and.md`.

<div class="dg-title">The CPU stops being storage and starts computing</div>
<div class="dg-sub">Offloading ships weights over PCIe every step. Co-compute leaves cold experts where they live.</div>

```mermaid
flowchart LR
  T["Tokens<br/><small>routed to experts</small>"] --> R["Router<br/><small>skewed expert load</small>"]
  R -->|hot experts| G["GPU<br/><small>LoRA Experts in spare VRAM</small>"]
  R -->|cold experts| C["Host CPU<br/><small>layout-aware expert math</small>"]
  G --> U["Update<br/><small>LoRA adapters only</small>"]
  C --> U
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class R loop
  class G,C core
  class U exit
```

<div class="dg-legend">Blue is input, amber is the routing decision, purple is where compute runs, green is the update.</div>

## Key points
- **Why offloading hurts MoE.** Only a few experts fire per token, but offloading systems still move whole expert blocks across PCIe, and repacking memory layouts adds more overhead.
- **Layout-aware memory engine** avoids the repacking. **Skew-tolerant scheduling** handles the fact that a few experts get most tokens.
- **LoRA Experts** use leftover VRAM for low-rank adapters on the experts, which speeds convergence under a tight memory budget.
- Drop-in backend for existing fine-tuning stacks.

## Relation to the wiki
- Extends the memory-hierarchy thread in [memory hierarchy](../hardware/memory-hierarchy.md): the paper treats host RAM and CPU as a first-class tier, not overflow.
- Same family as yesterday's expert-offload and MoE-routing work (see the 12-11 digest on how predictable expert routing is): routing skew is the lever.
- Gap: 2K context at 671B is the headline memory number; the 128K claim is on smaller frontier MoEs.

**Research angle.** The CPU path wins only if expert load is skewed and DRAM bandwidth is high. Open question: how does throughput move on CPUs with less memory bandwidth, and does the same split help inference-time expert placement?
