---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10041
url: https://huggingface.co/papers/2612.10041
arxiv_url: https://arxiv.org/abs/2612.10041
date: 2026-12-08
---

# Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages

We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-upscaled 11B architecture and a multilingual continual pre-training stage shared with v3.1. We describe the training pipeline and evaluate base, supervised fine-tuned, and final instruction-tuned checkpoints across a diverse suite of benchmarks.
  On a multilingual competency-map benchmark comprising 1,800 tasks, v3.2 improves the overall judge-based score from 7.35 to 8.43, outperforming v3.1 in 13 of 14 competency groups, with the largest gains in tool use (+2.69 points) and agentic capabilities (+2.63 points). The model achieves the highest reported scores within the Bielik series on the Open PL LLM Leaderboard (68.39 for Instruct and 68.47 for SFT), the Polish Medical Leaderboard (52.18%), INCLUDE, and Belebele, reaching 86.31% accuracy in reading comprehension in the case of European languages.
  Under matched serving conditions, v3.2 passes all 100 framework integration checks and all 64 strict-response probes. A separate controlled BFCL evaluation demonstrates improved single-turn function calling. With dedicated reasoning disabled, v3.2 achieves 88.7% accuracy on five-language MGSM, exceeding both evaluated reasoning configurations of v3.1.
  These results highlight the potential of post-training to substantially improve multilingual and agentic capabilities while keeping the model size unchanged. They also identify remaining challenges in long-horizon task completion and reasoning-budget calibration.
