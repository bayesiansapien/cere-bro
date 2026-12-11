---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2611.41415
url: https://huggingface.co/papers/2611.41415
arxiv_url: https://arxiv.org/abs/2611.41415
date: 2026-12-10
---

# StreamTAP3D: Streaming 3D Point Tracking with Hybrid Memory

Perceiving 3D motion in live video calls for point tracking that responds to each frame as it arrives, without waiting for future observations. Many existing methods rely on offline full-video processing or multi-frame sliding windows, incurring lookahead latency or memory costs that grow with video length. We present StreamTAP3D, a streaming framework that tracks 3D query points from monocular RGB video strictly causally under a bounded memory budget. To capture temporal context, we introduce a hybrid long-short-term streaming memory that compresses long-term trajectory history into constant-size states while retaining fine-grained short-term motion context. To stabilize 3D refinement under noisy online geometry, we design a coupled 2D-3D streaming architecture that uses geometry-independent 2D predictions to guide 3D iterative refinement and promote 2D-3D consistency, while letting the 3D branch benefit from abundant 2D tracking data. Given 384x512 video streams, StreamTAP3D tracks 256 points at 17 FPS under 10 GB of VRAM, including the cost of streaming reconstruction. Extensive experiments across four 3D tracking datasets demonstrate that StreamTAP3D, with zero lookahead latency, remains competitive with offline and sliding-window methods that access future frames.
