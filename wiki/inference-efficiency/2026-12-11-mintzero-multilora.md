# MintZero: multi-LoRA training without GPUs waiting for each other

[Source](https://arxiv.org/abs/2612.15016) · [Raw](../../raw/huggingface/2026-12-10-multi-lora-training-synchronization-is-all-devices-don-t-nee.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** A frozen backbone means tenant jobs never need to synchronize across GPUs, worth up to 5.58x throughput. Many customers fine-tune small LoRA adapters (low-rank add-ons) on one shared model. MintZero removes the cross-GPU waiting that this normally causes.

<div class="dg-title">Each GPU works alone and ships gradients to the host</div>
<div class="dg-sub">Weights are read from peers without the peer having to take part.</div>

```mermaid
flowchart LR
J["Tenant jobs<br/><small>many LoRA sessions</small>"] --> Q["Scheduler<br/><small>steals tail batches</small>"]
  Q --> G["Any idle GPU<br/><small>runs one microbatch</small>"]
  W["Base shards<br/><small>read from peers</small>"] --> G
  G --> H["Host memory<br/><small>compact adapter gradients</small>"]
  H --> O["CPU optimizer<br/><small>updates asynchronously</small>"]
  class J input
  class G,W core
  class Q loop
  class H,O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the jobs, purple is GPU work, amber is scheduling, green is the host side.</div>

## Key points

- Equal to FSDP2 for one session (1.00x to 1.06x).
- Up to 5.58x with fewer samples than GPUs, and up to 1.90x at one sample per GPU.
- 1.19x to 1.29x over an offline-planned LoRAFusion under online arrivals.
- 98.2% active GPU utilization under bursty arrivals.

## Mechanism

No collective communication at all: one-sided weight reads, gradients offloaded after each microbatch, and optimizer updates on host CPUs while step order per session is kept.

## Relation to prior pages

- Thinking Machines opened Tinker Serving and partnered with Palantir this week, both built on many small adapters.

## Gaps

Tested on 9B and 27B models. Large clusters, slow interconnects and ranks above the tested range are open.

## Related

[gpu-kernels](../hardware/gpu-kernels.md)
