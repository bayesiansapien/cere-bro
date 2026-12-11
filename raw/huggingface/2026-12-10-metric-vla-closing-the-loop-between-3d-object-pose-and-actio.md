---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2611.37830
url: https://huggingface.co/papers/2611.37830
arxiv_url: https://arxiv.org/abs/2611.37830
date: 2026-12-10
---

# Metric-VLA: Closing the Loop Between 3D Object Pose and Action

Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right". Following these commands requires tracking the object's motion and determining how much remains to reach the target, quantities that current VLAs typically leave implicit. We present Metric-VLA, which closes the loop directly between 3D object pose and action. A goal reasoner combines visual grounding with geometric composition to translate the instruction into a 3D object goal pose. Two continuous pose tokens provide the action expert with the current pose of the commanded object and its remaining residual to the goal. After each action chunk, a CAD-free tracker fuses visual tracks with gripper kinematics to update the object pose and goal residual. The consequence of acting becomes the next condition for planning. We evaluate metric instructions, spatial relations, and their compositions using the achieved object pose. For this, we introduce LIBERO-Pose and ROP to benchmark simulated and real robot actions. On LIBERO-Pose, Metric-VLA outperforms the strongest of seven learned baselines, raising overall success from 17.4% to 71.3%; on ROP, it improves over π_{0.5} from 24.0% to 72.7%. Project page: https://colin-de.github.io/Metric-VLA/
