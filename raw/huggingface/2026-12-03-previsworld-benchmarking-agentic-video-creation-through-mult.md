---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.122776+00:00
arxiv_id: 2612.02018
url: https://huggingface.co/papers/2612.02018
arxiv_url: https://arxiv.org/abs/2612.02018
date: 2026-12-03
---

# PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization

Modern video generators produce photorealistic imagery, but often struggle to maintain physical plausibility or follow precise directorial instructions for scene layout, trajectories, interactions, and camera staging. Agentic 3D previsualization bridges this gap by using code agents to construct executable Blender scenes and render proxy animations that guide downstream omni-reference video models. However, current agentic video pipelines combine multiple components, including the code agent, execution harness, proxy granularity, prompt engineering, and generative backend. Evaluating only the final videos makes it difficult to assess the contribution of each component or identify key bottlenecks. To disentangle this pipeline, we introduce PrevisWorld, a benchmark organized around three carefully designed proxy levels: spatial blockouts (L1), articulated actions (L2), and detailed part geometry (L3). The benchmark covers 205 tasks across text, image, and video inputs, varying proxy detail while keeping each task's creative goal fixed. This design supports a systematic evaluation of component capabilities and failure modes across proxy levels. We use an evidence-grounded evaluation protocol to track task requirements from upstream proxy correctness to downstream conditioning fidelity, perceptual realism, and end-to-end task fulfillment. Experiments with eight frontier code agents and six state-of-the-art omni-reference video models reveals how upstream 3D construction, cross-modal prompting, and downstream reference conditioning interact across proxy levels, providing clear design principles for controllable agentic video generation.
