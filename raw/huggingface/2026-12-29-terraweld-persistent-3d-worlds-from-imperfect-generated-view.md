---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42213
url: https://huggingface.co/papers/2612.42213
arxiv_url: https://arxiv.org/abs/2612.42213
date: 2026-12-29
---

# TerraWeld: Persistent 3D Worlds from Imperfect Generated Views

World generation requires high-quality novel views as well as persistent 3D reconstructions that preserve scene structure and texture detail at novel viewpoints. We present TerraWeld, which reconstructs persistent 3D Gaussian scenes from sparse generated panoramas by first building a geometric scaffold and then welding visual details into it one location at a time. We refine geometry predicted by a camera-conditioned feed-forward 3D reconstruction model through patch-wise depth alignment (TerraAlign) to reduce cross-view surface separation and establish a coherent scene scaffold. A tailored feed-forward Gaussian predictor (TerraInit) then initializes scene attributes to improve rendering at novel viewpoints while preserving the recovered geometry. For scene refinement, our location-wise scene-welding strategy (3D Spot-Welding) samples scene locations one at a time. At each location, we render directional views spanning the surroundings and restore them with a single-step, reference-conditioned diffusion transformer (TerraFix). We keep the restored targets fixed and perform multiple Gaussian updates to consolidate local texture details before moving on. Experiments on 50 scenes show higher mean visual-quality and aesthetic scores and lower mean tracking and flow-cycle errors than the compared reconstruction baselines. Ablation studies support the roles of depth alignment and learned initialization, while target reuse reduces restoration calls relative to per-step refresh. Project page: https://ealicesora.github.io/TerraWeld/
