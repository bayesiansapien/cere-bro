---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.653143+00:00
arxiv_id: 2611.38517
url: https://huggingface.co/papers/2611.38517
arxiv_url: https://arxiv.org/abs/2611.38517
date: 2026-12-01
---

# Sharing Corrections across Tasks: A Study of Generalizable Action Editing for Pretrained Robot Policies

Action-editing methods refine frozen robot policies via online reinforcement learning, typically one task at a time. We test whether a single shared editor transfers to editor-held-out tasks, on which the base policy was fine-tuned but no editor was trained. On LIBERO-130, editors trained on 112 source tasks under three recipes raise mean held-out success from 23.3% to 50.0-57.6% with no update on those tasks. Each base-editor episode pair is rescued, kept, harmed, or still failed, and the gain is rescue minus harm. Rescue grows and harm falls with source breadth, while the source-task ranking of six 16-task recipes does not carry over to held-out tasks. Gains concentrate on tasks the base rarely solves, and harm on tasks it solves at least half the time. Harm follows correction size: soft-penalty recipes harm 4.9-6.2% of held-out episodes, against 10.2% with output bounds, and halving the correction at inference lowers harm. A fixed source-mean correction nearly matches the bounded editor but falls 12.0-18.1 points below the soft-penalty editors, which depend on live context. In single-task adaptation, pretraining halves critic loss under every recipe; offline source replay more than doubles retained source success under the additive soft penalty without lowering target success, while the bounded recipe stays below the base. With a different base and simulator (RoboTwin), a four-task editor repeats the narrow-source pattern of two-task LIBERO editors: it raises source-task success from 74.6% to 84.1% and lowers it on 12 others. ReSOP, our asynchronous system, trains the 112-task bounded editor in 167 GPU-hours.
