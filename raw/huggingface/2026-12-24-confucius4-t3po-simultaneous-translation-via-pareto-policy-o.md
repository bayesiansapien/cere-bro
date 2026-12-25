---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.36232
url: https://huggingface.co/papers/2612.36232
arxiv_url: https://arxiv.org/abs/2612.36232
date: 2026-12-24
---

# Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization

Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam Search Segmentation (SIBS) constructs segment-aligned data using the target model itself as the translator. It combines latency-guided segmentation sampling with soft linguistic weights and iterative beam search scored by full-text translation quality, providing model-aligned supervision for streaming cold-start. Second, Frontier-Aware Trajectory-GRPO (FAT-GRPO) augments sampled rollouts with shared-prefix alternatives that explore earlier or later commitment. Its Satisficing Pareto Advantage (SPA) prioritizes quality-aware Pareto ranks and regulates within-rank latency preferences, rather than ordering all trajectories by a fixed-weight scalar reward. This encourages exploration of quality--latency trade-offs while discouraging low-quality, low-latency shortcuts. Built on Qwen2.5-14B-Instruct, our model achieves 86.95 COMET with a mean source-segment length of 4.50 words on ACL 60/60 English--Chinese; its low-latency setting achieves 85.65 COMET at 2.82 words. Evaluations on RealSI, newstest2021, and CoVoST 2 further characterize its quality--latency trade-offs, and training comparisons show greater frontier advancement than a scalar-reward GRPO baseline. We release the model at https://github.com/netease-youdao/Confucius4-T3PO.
