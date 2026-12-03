---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.40699
url: https://huggingface.co/papers/2611.40699
arxiv_url: https://arxiv.org/abs/2611.40699
date: 2026-12-02
---

# EZCAM: Data, Benchmark, and Policy for Embodied Photography

Photography represents one of the largest consumer markets worldwide. However, capturing compelling photographs has long relied on human judgment to actively adjust 3D viewpoints and framing, giving rise to professional photographers. We introduce Embodied Photography, which delegates this decision-making processtoAI:anagentobservesego-centricRGBviewsandexecutescontinuous6-DoFactionsin3Dspacetoseek stronger compositions. Lacking interactive testbeds and aligned trajectory data, prior work relies on 2D edits, open-loop generation, or per-scene search rather than generalizable 3D policies. We build EZCAM: (1) Data: Automated curation and graph search across Internet videos, game engines, and 3D Gaussian Splatting (3DGS) yield 443,811 score-ascending records (347,111 Internet clips, 61,000 game, and 35,700 3DGS trajectories) pairing RGB streams with 6-DoF motions. (2) Benchmark: A 49-scene 3DGS interactive benchmark enables free 6-DoF capture under continuous-path 3D collision checking and unified step budgets. (3) Policy and Insights: We train EZCAM-Policy, a flow-matching Diffusion Transformer with an aesthetic-pretrained encoder and score conditioning that predicts 32-step 6-DoF action chunks for closed-loop control with dynamic onboard top-K shutter selection. Its design reflects two insights: (i) intermediate transitions have locally non-monotonic aesthetics, making long-horizon chunk prediction essential; and (ii) aesthetic pretraining and score features supply compositional priors absent in navigation backbones. EZCAM-Policy outperforms baselines across unseen aesthetic scorers on our benchmark, wins 93.8% of 1,590 blinded human preferences (N= 106) over per-scene best baselines, and transfers zero-shot to live game engines and a DJI Matrice 30T drone with NVIDIA Orin NX.
