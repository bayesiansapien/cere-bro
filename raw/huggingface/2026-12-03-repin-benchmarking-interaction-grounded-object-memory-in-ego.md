---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.125071+00:00
arxiv_id: 2612.01173
url: https://huggingface.co/papers/2612.01173
arxiv_url: https://arxiv.org/abs/2612.01173
date: 2026-12-03
---

# RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video

We introduce RePin, a benchmark for interaction-grounded object memory in egocentric video. Its three connected tasks (Instance Identification, Place Tracking, and Direction Estimation) link a past use event to a specific instance among similar objects, its latest resting place, and that place's direction from the current view. The target object is out of view for place and direction queries. Matched questions about the same object support controlled reference and evidence comparisons, measure joint correctness across tasks, and test whether answers update after the object moves. Built on HD-EPIC, RePin contains 5,669 questions and 20,653 question-reference combinations with human-reviewed components. We evaluate seven open-weight and two proprietary vision-language models. On shared questions with identical visual inputs, humans score 89-91%, exceeding the best proprietary scores by up to 31.7 percentage points. After an object moves, Place Tracking accuracy drops by 13-34 points for eight of the nine models, and six of the seven open-weight models choose the old place more often than the new one. Even with instance images for Place Tracking and correct place images for Direction Estimation, all three answers are correct for at most 38.9% of matched objects with proprietary models and 3.1% with open-weight models. These results show that current models do not reliably update an object's place and direction as it moves and the wearer's viewpoint changes. Project page: https://vjwq.github.io/RePin
