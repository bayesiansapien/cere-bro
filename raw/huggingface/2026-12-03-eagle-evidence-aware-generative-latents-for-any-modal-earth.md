---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.130921+00:00
arxiv_id: 2611.39279
url: https://huggingface.co/papers/2611.39279
arxiv_url: https://arxiv.org/abs/2611.39279
date: 2026-12-03
---

# EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation

Earth observation sensors measure different properties of a scene, but their availability varies across locations and dates. Reconstructing missing observations requires combining the available evidence while accounting for information that remains uncertain. We introduce Evidence-Aware Generative LatEnts (EAGLE) for generation and scene understanding from incomplete observations. EAGLE models encoded optical, SAR and elevation features as noisy linear views of a common latent, so any subset of sensors can be fused in closed form through a linear-Gaussian posterior. From this posterior, a deterministic predictor estimates the latent that the full sensor set would yield, and a conditional flow samples the remaining residual. Modality decoders reconstruct missing observations, while task-specific heads support scene understanding. The fusion model achieves lower reconstruction error than the tested transformer fusion with approximately 56 times fewer fusion parameters. Across four translation tasks, our deterministic predictor followed by the flow network reduces continuous ranked probability score (CRPS) by 6-37% compared with a flow network without a preceding deterministic predictor. Trained on TerraMesh, EAGLE achieves lower mean absolute error (MAE) than COP-GEN and TerraMind on every optical, radar and elevation target in our main comparison across 3,037 MajorTOM scenes, with scores averaged over 20 generated samples. The representation also supports missing-band reconstruction, hyperspectral adaptation, cross-sensor change detection and scene question answering, demonstrating its broader utility across generation and scene understanding.
