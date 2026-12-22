---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.22483
url: https://huggingface.co/papers/2612.22483
arxiv_url: https://arxiv.org/abs/2612.22483
date: 2026-12-21
---

# Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents

Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-MapX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud built online from RGB wrist-camera motion, without a depth sensor. Each point records its precision and recency; contradicted points are removed, and unseen space stays empty. The controller acts and previews against this cloud, while the planner queries it as measurements and metric views before committing to motion. On the RoboDojo Agent tasks without task-specific training, Uni-MapX scores 98.58/100 with GPT-6.3 Astra (98.7% success) and 92.36 with Gemini 4 Neon, both above all entries on the public Agent board. Complete code and raw evaluation data are available at https://github.com/zhaolin-Sun-AI/Uni-MapX.
