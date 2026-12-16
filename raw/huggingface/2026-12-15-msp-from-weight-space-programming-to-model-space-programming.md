---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20369
url: https://huggingface.co/papers/2612.20369
arxiv_url: https://arxiv.org/abs/2612.20369
date: 2026-12-15
---

# MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents passed up to 28 of 33 runs. In case studies, agents' architecture edits lifted Uni-Mol chirality AUROC from chance to above 0.87 and recovered overlapping cells in Cellpose-SAM, where fixed-architecture baselines failed. These results show that a model's input representation and output space bound what weight editing can repair. MSP makes the architecture an editable target for zero-gradient repair, and MSP-Bench offers a common protocol to test when joint edits are needed and whether they preserve normal behavior.
