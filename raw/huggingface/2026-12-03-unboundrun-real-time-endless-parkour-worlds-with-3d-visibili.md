---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.126156+00:00
arxiv_id: 2612.02942
url: https://huggingface.co/papers/2612.02942
arxiv_url: https://arxiv.org/abs/2612.02942
date: 2026-12-03
---

# UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory

Playable generative worlds must preserve the appearance of previously rendered surfaces across long-horizon revisits during real-time exploration -- a capability we call interactive appearance persistence. Evaluating this capability under real-time interaction requires trajectories that combine rapid, controllable actions with nonlinear motion and long intervals between visits. Benchmarks based on passive video, short rollouts, or gradual camera motion capture only part of this setting. To generate these conditions reproducibly, we construct a procedural parkour environment that lets us vary scene layouts, control routes, and replay them with exact geometry. We use it to build Parkour-Revisit for geometry-aligned evaluation and UnboundRun-Pairs for synchronized whitebox-RGB supervision. We address this task with UnboundRun, a real-time world model that combines agent-guided course extension with a two-step causal renderer conditioned on whitebox observations and a style frame. Its training-free 3D visibility-guided memory uses exact engine geometry to retrieve historical key-value entries according to occlusion-aware surface visibility and restricts attention within those entries to tokens corresponding to currently visible surfaces. On Parkour-Revisit, UnboundRun reduces revisit LPIPS from 0.380 with FIFO-19 to 0.314 with the renderer and active-history budget held fixed. The full pipeline achieves 40 FPS at 832x480 on three GPUs.
