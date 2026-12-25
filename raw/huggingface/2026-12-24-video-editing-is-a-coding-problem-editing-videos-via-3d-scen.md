---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39604
url: https://huggingface.co/papers/2612.39604
arxiv_url: https://arxiv.org/abs/2612.39604
date: 2026-12-24
---

# Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. In contrast, our core idea is to shift video editing from pixels to executable 3D scene code. Because code is structured, exact to compute, and the native language of modern LLM coding agents, this interface unlocks long-horizon planning, geometric computation, and physics simulation with no video-editing training. We build a two-loop editing workflow driven by general coding agents. A reconstruction agent first lifts a source video into a reusable 3D scene program. In the inner loop, an editing agent rapidly tests and refines the 3D scene code and edits the first frame as needed, without costly video generation. In the outer loop, the agent evaluates the generated video against the editing instruction and uses visual feedback to guide further revisions in the inner loop. Ours ranks first among general-purpose video editors on all four public benchmarks, which test instruction following, compositional editing, reasoning, and physical consistency.
