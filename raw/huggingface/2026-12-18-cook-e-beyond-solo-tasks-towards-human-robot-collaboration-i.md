---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.27404
url: https://huggingface.co/papers/2612.27404
arxiv_url: https://arxiv.org/abs/2612.27404
date: 2026-12-18
---

# COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks

Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current embodied policies to collaborate with humans in practice remains unclear. We introduce COOK-E (COllaborative Open Kitchen-Evaluation), an HRC benchmark comprising five long-horizon kitchen tasks designed to capture the diverse challenges of real-world collaboration, including sequential and parallel collaboration, fine-grained manipulation, time-dependent constraints, and shared-resource constraints. We develop an adaptive human partner that integrates a vision-language model (VLM) with a custom-built state engine to facilitate dynamic collaboration. Evaluations of frontier generalist embodied agents, including GPT-6 Astra, Gemini 4 Argon, Claude Opus 5.5, and Claude Fable 5.2, as well as vision-language-action (VLA) models, show that, on average, human-robot teams perform worse than humans working alone in both simulation and the real world. These robot failures do not arise from a single capability bottleneck but rather from the compounding effects of imprecise manipulation, insufficient planning, and high inference latency, which collectively obstruct shared workspaces and require human recovery. Our metrics capture episode completion, team efficiency, human burden, human delayed time, robot contribution, and robot response, providing a comprehensive assessment of collaborative performance.
