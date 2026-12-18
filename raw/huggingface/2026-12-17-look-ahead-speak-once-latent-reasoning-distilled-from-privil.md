---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161310+05:30
arxiv_id: 2612.15943
url: https://huggingface.co/papers/2612.15943
arxiv_url: https://arxiv.org/abs/2612.15943
date: 2026-12-17
---

# Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles

Vision-language agents solve long-horizon visual puzzles better when they reason before acting, but explicit reasoning incurs thousands of tokens per move, and fine-tuning agents to write out their reasoning generalizes poorly. Latent reasoning is far cheaper, yet it is unclear what latent steps should contain, and agents often ignore them. In puzzles and games, however, the correct reasoning is available during training: the game engine knows the true state, and an exact solver knows the optimal plan. We introduce PLAR, which distills this privileged reasoner into the latent reasoning of a visual agent. Each group of latents is trained to decode the board after one more planned move, forming a multi-step lookahead. A latent bottleneck, an attention mask that lets the action attend only to the latents, forces the agent to act through it. For puzzles that show the full board only on the first screen, such as a maze whose map is visible at the start but afterwards only around the agent, a few latents are carried across moves as a memory, and reinforcement learning refines the agent on its own play. On harder puzzles unseen in training, PLAR with Qwen3-VL-4B reaches 60% success with only 10 latents per move, versus 49% for action-only fine-tuning and 32% for a text world model writing 486 tokens per move, and outperforms latent reasoning without step targets (e.g., Coconut) and latents that predict future screen features, across five models from three families. With the same number of latents, the gain comes from looking ahead: latents that only encode the current board help little, and success grows with more lookahead steps at test time. On memory puzzles, the memory raises success from 34% to 72% over the same training without it, and reinforcement learning lifts the harder puzzles from 60% to 67%.
