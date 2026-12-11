---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2611.40627
url: https://huggingface.co/papers/2611.40627
arxiv_url: https://arxiv.org/abs/2611.40627
date: 2026-12-10
---

# Palimpsest: Spatial Belief Improvement through Self-Evolving Agents

Spatial reasoning from video requires integrating partial observations across time and viewpoints. Missing objects and incorrect labels in the initial world can affect multiple answers about the same scene. We introduce Palimpsest, an agent that builds an executable spatial world before receiving any questions. The world links entity names and geometry to their supporting video observations. When an entity has weak support or a question exposes an unresolved reference, the agent revisits relevant views and writes accepted revisions back to the world. Spatial programs then compute answers from the revised records. Across 380 ReVSI scenes, Palimpsest scores 67.2, a gain of 19.9 points over direct video answering with the same model backbone. In a separate test of missing-object recovery, revisions triggered only by other questions improve the score by 7.21 points over the world before recovery. This amounts to 87% of the gain obtained when all questions are allowed to trigger recovery.
