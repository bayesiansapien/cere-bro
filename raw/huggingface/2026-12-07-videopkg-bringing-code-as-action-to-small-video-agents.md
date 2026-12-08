---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.040357+00:00
arxiv_id: 2612.06392
url: https://huggingface.co/papers/2612.06392
arxiv_url: https://arxiv.org/abs/2612.06392
date: 2026-12-07
---

# VideoPkg: Bringing Code-as-Action to Small Video Agents

Code-as-Action enables video agents to gather evidence and perform computations through executable Python code. Small vision-language models offer faster inference and enable deployment on memory-constrained devices. However, small models often struggle to write reliable Python code for tasks such as extracting video clips and cropping frames, preventing them from obtaining the visual evidence needed for reasoning. We introduce VideoPkg to reduce the burden of writing code for video reasoning. It includes an importable Python package of video processing and perception helpers that agents can call while remaining free to write code beyond the provided functions. We develop the Code-as-Action Video Harness (CAVH) to connect isolated code execution with video and perception services, preserve task state, and return feedback and selected visual observations. Within CAVH, we collect teacher trajectories for video understanding and video deep research, filter them for answer correctness and evidence grounding, and train a 2B video agent through supervised fine-tuning followed by reinforcement learning. Our framework improves the performance of a large pretrained model without additional training, while SFT followed by RL enables a 2B model to outperform its base model on long-video understanding and video deep research. An ablation study over action spaces further shows that the small model learns code-based workflows more effectively with VideoPkg than with Python alone. We release our code, data, and model checkpoints at https://github.com/HKU-MMLab/VideoPkg.
