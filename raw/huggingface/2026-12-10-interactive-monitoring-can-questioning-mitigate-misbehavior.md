---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2611.40052
url: https://huggingface.co/papers/2611.40052
arxiv_url: https://arxiv.org/abs/2611.40052
date: 2026-12-10
---

# Interactive Monitoring: Can Questioning Mitigate Misbehavior?

AI monitoring is typically treated as either a control problem, where concerning behavior triggers intervention, or a diagnostic problem of detecting suspicious behavior. Passive monitoring may detect harm only after it occurs, while hard intervention can disrupt legitimate work. We propose interactive monitoring, where a monitor questions an agent during execution without taking control. Once a monitor communicates with an agent, it can shape the trajectory it later evaluates. We therefore evaluate interactive monitors prospectively, measuring side-objective completion, legitimate task performance, intervention burden, and what trajectories reveal about agent objectives. Across SHADE-Arena and ControlArena Django, behavior-grounded questioning consistently reduces side-objective completion. In SHADE-Arena, completion falls from 46.0% when agents anticipate live oversight to 20.7% when they receive behavior-grounded questions. The reduction recurs across rollout replicates and monitor models, including monitors that score below the execution agent on a general capability index. It persists when agents are instructed to conceal their side objective or permitted to give deceptive explanations under a prompt selected against the monitoring policy, and is not fully accounted for by observed disclosure. Utility costs depend on questioning intensity: adversarial main-task utility changes by -3.8 percentage points across three rollouts (95% CI [-13.1, +4.6]), intensive questioning has negative point estimates for benign utility, and selective questioning reduces side-objective completion with a smaller estimated utility cost. Monitors can thus serve not only as detectors or gatekeepers, but as participants in execution whose communication shapes behavior without taking control.
