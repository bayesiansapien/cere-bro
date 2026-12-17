---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.12715
url: https://huggingface.co/papers/2612.12715
arxiv_url: https://arxiv.org/abs/2612.12715
date: 2026-12-16
---

# State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning

Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a planner's evolving weaknesses. We propose STAMP, a two-stage proposer-planner co-evolution framework that adaptively synthesizes training tasks to address these limitations. In Stage 1, we optimize the proposer's task distribution using two complementary rewards: a difficulty-anchor reward that prioritizes feasible tasks near the planner's current capability, and a state-aware reward that identifies tasks whose difficulty stems from insufficient understanding of the underlying world state. In Stage 2, we sample targeted tasks from the adapted distribution and train the planner using a Thought-Action-State format that explicitly models action reasoning and state transitions. By alternating these stages, STAMP progressively adapts its training distribution to the planner's evolving capabilities. We evaluate STAMP on five datasets spanning three domains: video-based goal-oriented planning, visual puzzle solving, and embodied robot manipulation. Without directly training the planner on annotated benchmark videos, STAMP consistently outperforms untargeted task synthesis and achieves competitive or superior performance against strong baselines. Ablation studies further demonstrate the contributions of the proposed components and the benefits of iterative co-evolution. These results establish adaptive, state-aware task synthesis as a promising direction for continually improving multimodal planning beyond fixed annotated training datasets.
