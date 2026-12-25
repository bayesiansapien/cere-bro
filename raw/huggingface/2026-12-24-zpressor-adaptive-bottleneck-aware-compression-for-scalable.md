---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.38455
url: https://huggingface.co/papers/2612.38455
arxiv_url: https://arxiv.org/abs/2612.38455
date: 2026-12-24
---

# ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS

Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in latent NVS suffers quadratic slowdown and attention dilution. Existing compression strategies either rely on fixed anchor budgets and clean camera poses or rebuild target-aware merge trees for each query camera, limiting adaptability to varying scene coverage and pose noise while preventing reusable global 3DGS construction. To address these limitations, we present ZPressor++, a pose-free and query-agnostic view compression framework applicable to both explicit 3DGS and latent NVS. Operating solely on encoded visual features, ZPressor++ constructs a multi-scale spherical RBF similarity matrix and determines the required anchor count from its exponential spectral entropy. Using the same kernel, it selects anchors via deterministic maximum coverage and links each anchor to a bounded overlapping neighborhood of visually similar support views. Cross-view features are then fused with log-affinity attention bias through compression-ratio-conditioned AdaLN-Zero blocks and a zero-initialized residual gate. Across six explicit 3DGS and latent NVS backbones on DL3DV-10K, RealEstate10K, and zero-shot ACID up to 120 input views, a single checkpoint per backbone eliminates memory exhaustion and adapts anchor capacity automatically without retuning. It also substantially accelerates dense latent NVS rendering while consistently improving reconstruction fidelity. Video results, code, and pretrained checkpoints are available at https://lhmd.top/zpressorpp/.
