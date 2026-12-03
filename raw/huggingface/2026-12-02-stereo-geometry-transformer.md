---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.01501
url: https://huggingface.co/papers/2612.01501
arxiv_url: https://arxiv.org/abs/2612.01501
date: 2026-12-02
---

# Stereo Geometry Transformer

We present Stereo Geometry Transformer (SGT), a large transformer for full-resolution stereo matching with strong zero-shot generalization. Despite the success of transformers in 3D vision, effective model scaling for full-resolution stereo matching remains challenging. SGT retains simple geometric guidance and uses standard vision transformer architectures for disparity initialization and iterative refinement, maintaining dense features, recurrent states, and disparity predictions at full image resolution. Our analysis identifies refinement as a key performance bottleneck and guides the development of an effective scaling strategy. Naively increasing model capacity, however, can destabilize training. We therefore introduce a simplified mixture-of-Laplace loss that improves the conditioning of uncertainty prediction, stabilizing optimization and enabling more effective model scaling. Extensive experiments demonstrate state-of-the-art results in both zero-shot and in-domain evaluations on standard stereo benchmarks. In particular, SGT reduces zero-shot Bad-1 error by 42.3\% on the ETH3D test leaderboard relative to the strongest compared baseline.
