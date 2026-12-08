---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.046485+00:00
arxiv_id: 2612.02063
url: https://huggingface.co/papers/2612.02063
arxiv_url: https://arxiv.org/abs/2612.02063
date: 2026-12-07
---

# Synthetic Triangulation Matting for Translucent Color-Key Assets

Translucent structures such as veils, glassware, and thin fabrics cannot be uniquely separated from a single uniform screen because three RGB channels must specify both foreground color and alpha. Classical triangulation resolves this ambiguity by photographing the subject against two known backgrounds, yet pre-generated illustration assets exist on one screen and cannot be reshot. We propose Synthetic Triangulation Matting (STM), a multi-observation method that prompts an instruction-guided image editing model for two recolored-screen views rather than an alpha channel. STM measures the realized screen colors, filters geometric drift via similarity registration, gates local edits by orthogonal residuals, and solves a weighted joint objective anchored on the original screen image. On four synthetic scenes with ground-truth alpha, joint STM lowers alpha MAE from 0.2023 to 0.0022 relative to a single-key baseline and achieves 25 times lower alpha MAE than trimap-assisted closed-form matting. Under identical gates, the weighted three-view joint objective suppresses opaque ghosts by more than an order of magnitude relative to pairwise consensus estimation, and doubling the weight on the original image reduces alpha MAE by a further 9-18% under perturbed edits. On a real veil and umbrella, joint STM keeps the layer translucent (0.258-0.298 transmission), whereas single-image baselines solve it as a nearly opaque green sheet (0.015-0.084 transmission and at least 2.7 times higher green excess per asset). An audit of real edits shows that the editor preserves opaque edges (F1 0.939-0.981) yet can repaint up to 36.5% of opaque pixels, so structure checks and ghost-sensitive gating are both required.
