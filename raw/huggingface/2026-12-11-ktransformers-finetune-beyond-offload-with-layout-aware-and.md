---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.13730
url: https://huggingface.co/papers/2612.13730
arxiv_url: https://arxiv.org/abs/2612.13730
date: 2026-12-11
---

# KTransformers-FineTune: Beyond Offload with Layout-Aware and Schedule-Optimized Heterogeneous MoE Fine-Tuning

Fine-tuning trillion-parameter Mixture-of-Experts (MoE) models locally is essential for privacy-sensitive adaptation, but existing GPU-CPU offloading systems are bottlenecked by PCIe bandwidth and memory bloat in sparse MoE fine-tuning. We present KTransformers-FineTune (KT-FT), a heterogeneous fine-tuning system that replaces offloading with co-compute, turning the host CPU into an active participant in MoE execution. KT-FT combines a layout-aware memory engine with skew-tolerant scheduling to eliminate repacking overheads, sustain efficient CPU execution, and avoid out-of-memory failures at long context lengths. To further improve utility under tight GPU memory budgets, KT-FT introduces LoRA Experts, which use residual VRAM to accelerate convergence and improve final model quality. Across frontier MoE models, KT-FT delivers 4.0 to 16.1 times the fine-tuning throughput of prior offloading systems and scales to 128K-token contexts without OOMs. It also enables the fine-tuning of the 671B-parameter DeepSeek model with a 2K-token context in BF16 precision using merely 10 GB of GPU VRAM alongside the host CPU. As a drop-in backend for existing fine-tuning stacks, KT-FT has already seen adoption in open-source communities, small- and medium-sized enterprises, and foundation-model teams, making privacy-preserving adaptation of trillion-parameter MoE models practical and cost-effective.
