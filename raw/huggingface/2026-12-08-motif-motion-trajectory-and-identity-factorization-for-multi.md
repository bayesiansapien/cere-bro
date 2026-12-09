---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10066
url: https://huggingface.co/papers/2612.10066
arxiv_url: https://arxiv.org/abs/2612.10066
date: 2026-12-08
---

# MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

Controllable video generation methods typically specify motion through references aligned to the output video, coupling articulation to the placement, scale and viewpoint of the reference. This complicates reusing a performance for different characters or composing independently sourced motions in one scene. To address this, we present MoTIF, a multi-subject video generation framework that decouples identity, trajectory and motion, allowing each to be specified independently for every subject. Since paired data for such controls does not exist, we develop an automatic data pipeline that extracts factorized controls from in-the-wild videos, together with modeling representations that keep each control disentangled and bound to its subject. Trained on these controls, MoTIF composes motion videos and pose keyframes along a timeline, and generates coherent motion through intervals without motion control. Compared with state-of-the-art omni video models, MoTIF performs consistently across identity, trajectory and motion control in reconstruction, composition and multi-subject generation. In multi-subject temporal composition, it reduces pose error by 17\% and achieves 2.5times the identity accuracy of the best baseline. Additionally, MoTIF transfers motion in spatially unaligned settings and maintains its performance as the number of subjects increases. Overall, MoTIF enables a compositional workflow for reusing motion references across characters and over time, without requiring spatial alignment with the generated video.
