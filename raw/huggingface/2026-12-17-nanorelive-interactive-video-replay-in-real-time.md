---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161998+05:30
arxiv_id: 2612.27224
url: https://huggingface.co/papers/2612.27224
arxiv_url: https://arxiv.org/abs/2612.27224
date: 2026-12-17
---

# NanoRelive: Interactive Video Replay in Real Time

Interacting with a captured video requires faithful visual feedback as users change the camera, revisit moments, and edit objects. We present NanoRelive, a framework for real-time video replay across diverse real-world scenes. Our key insight is to store the world in an editable scene proxy and compact scene tokens, making high-fidelity replay a lightweight refinement task after each interaction. A shared scene builder predicts geometry, constructs a Gaussian proxy analytically, and aggregates source observations into compact scene tokens. These tokens provide global context in fewer tokens, while the rendered proxy guides one-step synthesis. Joint image and geometry supervision adapts the shared representation for generation while preserving geometric capabilities. Editing the Gaussian proxy provides object control through the same refinement interface. Across static and dynamic tasks, NanoRelive synthesizes novel views at 43 FPS, with 20.9x the rendering throughput and 43% less peak GPU memory than InSpatio 1.5.
