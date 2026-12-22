---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30218
url: https://huggingface.co/papers/2612.30218
arxiv_url: https://arxiv.org/abs/2612.30218
date: 2026-12-21
---

# Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness

General embodied navigation requires a robot to understand requests in any form and reach the right place in any environment. We present Etak, which combines an off-the-shelf vision-language model (VLM) and an off-the-shelf VLN model. At its core is Evolving Associative Memory (EAM), built on the insight that environment knowledge should stay close to raw experience and evolve with every task. EAM keeps the robot's trajectories, raw frames, and task outcomes. It associates fragments from different trajectories by semantic region to infer routes the robot has never traveled in full, and each new task confirms or corrects these associations. An agentic navigation harness lets the VLM supervise the whole task while the VLN model executes local goals, and multi-level verification catches and corrects errors during execution. We compare Etak with 15 state-of-the-art methods (six map-based methods and nine VLN models) on HM3D-OVON, A-EQA, and MMI-Nav, a challenging multi-modal instruction navigation benchmark we propose. Despite requiring no training, Etak outperforms all baselines on every metric across the three benchmarks. Over the strongest baseline on each benchmark, it achieves absolute improvements of 25.0% in success rate on HM3D-OVON, 24.2% in LLM-Match on A-EQA, and 29.4% to 39.1% in success rate on MMI-Nav. The code is available at https://github.com/I-ESC/Etak, and the dataset is available at https://huggingface.co/datasets/iesc/MMI-Nav.
