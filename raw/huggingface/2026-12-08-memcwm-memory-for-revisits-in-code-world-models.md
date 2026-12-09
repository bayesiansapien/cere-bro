---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.06486
url: https://huggingface.co/papers/2612.06486
arxiv_url: https://arxiv.org/abs/2612.06486
date: 2026-12-08
---

# MemCWM: Memory for Revisits in Code World Models

A code world model keeps its world as code and renders it with a video model through a proxy of depth and semantic classes. Structure persists in the code, but appearance exists only in the frames the renderer generated, and the renderer sees only a few seconds of them: when the camera returns to a facade, the proxy says where it is, but not what it looked like. A code world model needs no estimated geometry to remember: the proxy gives depth for every pixel, and the camera is part of the state. MemCWM lifts each pixel of the frame being rendered with its proxy depth, projects it into keyframes the renderer generated, and keeps the colour where a keyframe saw the same surface. The result is written into the reference channel the renderer already reads: no added attention tokens, no trainable module, no per-scene optimization. A revisit gate shows memory only on surfaces that have left the recent past or are now seen from much farther. We build it into a causal, four-step renderer on LTX-2.3 and render CARLA-Revisit with ground truth for both visits. There, memory lowers the renderer's LPIPS to its own first visits from .542 to .474 at 8% extra cost and keeps it closer to ground truth than every runnable baseline. Reading memory through the coarse proxy does nearly as well as through exact depth, and memory does better than doubling the renderer's history at about a seventh of the extra time. Back at the start of a walk round a block, memory restores the close view the renderer drew two minutes earlier, which its recent, distant views of the place could not keep.
