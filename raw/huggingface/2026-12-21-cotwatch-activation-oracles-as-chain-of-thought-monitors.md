---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30946
url: https://huggingface.co/papers/2612.30946
arxiv_url: https://arxiv.org/abs/2612.30946
date: 2026-12-21
---

# CoTWatch: Activation Oracles as Chain-of-Thought Monitors

Activation oracles (AOs) are models trained to answer natural-language questions about a model's activations. Here, we investigate to what extent activation oracles are suitable as chain-of-thought (CoT) monitors to flag potentially dangerous reasoning traces. Crucially, we study AOs' efficacy on CoT-related tasks, whether AOs are able to extract more information than surfaced in the reasoning trace, and to what extent trained monitors are robust against distribution shift. To facilitate our experiments, we introduce CoTWatch, a benchmark of seven mid-reasoning monitoring tasks labeled by the monitored model's own behavior, with a multilingual split in Chinese, German, Persian, and Swahili. Our results show that existing AOs encode more information than their supplied answers -- which we call the readout gap. To close this gap, we train MonitorAO as a multi-task CoT monitor. MonitorAO turns out to be the strongest and best-calibrated AO on CoTWatch, matches the average performance of task-specific linear probes, and outperforms a trained transcript monitor (TTM) that reads the surfaced reasoning trace at matched positions, though not one reading the full trace. On existing testbeds for AOs, MonitorAO scores similarly to or better than existing AOs. These results suggest that activation oracles are well-suited for CoT monitoring, which we deem particularly important as frontier models reason increasingly in latent space.
