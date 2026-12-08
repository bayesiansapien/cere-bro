---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.041708+00:00
arxiv_id: 2611.40739
url: https://huggingface.co/papers/2611.40739
arxiv_url: https://arxiv.org/abs/2611.40739
date: 2026-12-07
---

# GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos

Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compared with gripper-based manipulation, dexterous manipulation also demands more complex coordination and contact control, resulting in conservative demonstration speeds that imitation-learned policies inherit. We introduce GigaWorld-Policy-0.6, a WAM that addresses these limitations through unified human-robot action representations and temporally compressed policy learning. Our key insight is to express human arm motion and retargeted hand motion in a robot-compatible action space, enabling human videos and robot demonstrations to jointly supervise action generation and visual dynamics. We curate a large-scale egocentric dataset with arm end-effector and dexterous-hand joint trajectories and combine it with real-robot demonstrations for hybrid training, translating diverse human interaction experience into executable robot skills. To address the slow execution of imitation-learned policies, we introduce temporally compressed policy learning, using synchronized frame-strided action and video targets to teach faster, coordinated arm-hand motions while preserving action-visual alignment. Evaluations in simulation and the real world show that GigaWorld-Policy-0.6 ranks first on Bench2Dex and HandsOn, while achieving the strongest real-world performance, demonstrating the benefits of human-robot data integration and temporal compression.
