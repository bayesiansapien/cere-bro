---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.17336
url: https://huggingface.co/papers/2612.17336
arxiv_url: https://arxiv.org/abs/2612.17336
date: 2026-12-11
---

# Agentic Video Motion Editing with Point Tracks

Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: https://agentic-video-motion-editing.github.io/
