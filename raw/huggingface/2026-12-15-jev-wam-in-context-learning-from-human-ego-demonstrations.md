---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.09104
url: https://huggingface.co/papers/2612.09104
arxiv_url: https://arxiv.org/abs/2612.09104
date: 2026-12-15
---

# JEV-WAM: In-Context Learning from Human Ego Demonstrations

Humans can teach a manipulation task by showing it once. We study this problem as cross-embodiment in-context imitation: given one bare-hand video, a robot with fixed weights performs the demonstrated task in its own scene. Existing in-context imitation policies require prompts recorded in the robot's own sensorimotor space, whereas video-prompted world action models rely on thousands of paired human-robot demonstrations to bridge the embodiment gap in pixel space; in both cases, a single model must track task progress and control motion simultaneously. JEV-WAM bridges the embodiment gap in action space instead: human hand and robot demonstrations are both encoded as EGO, an event-adaptive sequence of virtual-gripper poses and openings, enabling in-context imitation to be learned from independent robot trajectory pairs alone. JEV-WAM also separates semantics from physics: JEV, a vision-language model aligned with EGO, selects the next segment to imitate in closed loop, and a world action model executes that segment by predicting future frames and decoding actions. On RoboTwin 2.0, JEV-WAM achieves 63.1% success in unseen scenes and 36.4% on held-out tasks, outperforming the strongest demonstration-conditioned baseline by 16.2 and 15.0 percentage points. On a real single-arm robot, it follows uncalibrated bare-hand videos zero-shot, retaining 90% of its robot-demonstration success without any paired human-robot data, while pixel-prompted baselines retain roughly a third.
