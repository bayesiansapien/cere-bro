---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11007
url: https://huggingface.co/papers/2612.11007
arxiv_url: https://arxiv.org/abs/2612.11007
date: 2026-12-08
---

# ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments. We present ReEmbody, a framework for zero-shot cross-embodiment data transfer that converts source demonstrations into real-ready training data without collecting task-specific target demonstrations. To preserve task relations and interaction order across embodiments, ReEmbody binds predefined task-family relation contracts to reconstructed source objects and extracts contact and timing evidence through source replay. These cues guide an LLM agent to develop controllers with target-specific grasps and motions and refine them through measured task and physical feedback. Accepted executions are rendered in a target workspace model, producing synchronized target-camera observations paired with target actions for policy fine-tuning. Across three tasks on two differently configured real robots, policies fine-tuned on the transferred data achieve 78.3-85.0% mean success without further real-world training. Across 16 RoboTwin 2.0 task-body pairs, ReEmbody achieves 67.7% controller success and 51.8% learned-policy success, compared with 50.9% and 33.3% for our RoboTwin code-generation baseline.
