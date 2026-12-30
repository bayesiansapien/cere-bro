---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2606.31093
url: https://huggingface.co/papers/2606.31093
arxiv_url: https://arxiv.org/abs/2606.31093
date: 2026-12-30
---

# Omni-Flow: A Decoupled Inference Framework for Compound Multimodal Models

Modern large multimodal models have evolved into rapidly iterating compound systems dynamically composing encoders, language backbones, diffusion/flow-matching modules, and codecs. Existing frameworks remain limited by fixed-stage pipelines and engine-private state-compute coupling, struggling with dynamic orchestration (e.g., inter-stage cycles) while coupling model code to orchestration glue, state movement, and deployment topology. We present Omni-Flow, a decoupled multimodal inference framework separating orchestration, state, and computation into three framework-owned planes. Control Flow orchestrates and routes via a statically declared, dynamically driven workflow graph supporting branching and inter-stage cycles; Data Flow extracts KV caches, intermediate tensors, and weights from engine-private GPU memory for unified management across single-GPU sharing and cross-node heterogeneous resharding; and Compute Flow hierarchically reuses mature LLM engines, consolidates shared codec and diffusion runtimes, and isolates model-specific operators. Model authors provide only a declarative workflow graph, per-role compute hooks, and deployment config; Omni-Flow has onboarded 20 public models with zero core model-specific branches. Evaluation shows cross-process decoupling and global KV management retain 97.3%-99.8% of native SGLang throughput, while cross-node heterogeneous resharding achieves 5.0x-11.4x native bandwidth including packing overhead and up to 1.95x faster TTFT. End-to-end on Qwen3-Omni, Omni-Flow improves closed-loop speech throughput by 22.1% over SGLang-Omni (with equivalent streaming operators), raising uncached image+text throughput by 43.6% and cutting TTFA tail latency by 38.2%; on BAGEL, it lifts concurrent understanding throughput by 14.2% over vLLM-Omni, while same-GPU weight sharing frees 25.4 GiB of GPU memory and cuts long-context TTFT tail latency by 30.8%.
