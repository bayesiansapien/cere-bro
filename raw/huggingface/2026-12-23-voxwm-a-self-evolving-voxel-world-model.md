---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37697
url: https://huggingface.co/papers/2612.37697
arxiv_url: https://arxiv.org/abs/2612.37697
date: 2026-12-23
---

# VoxWM: A Self-Evolving Voxel World Model

Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addressing and user interaction exactly, while independent neural operators--communicating strictly via discrete voxel reads and writes--perform neighbor-conditioned spatial expansion (VoxGen), autonomous off-screen physical evolution with static-preservation gating (VoxEvolve), and stateless single-frame rendering (Vox2Pix). On closed-loop end-to-end benchmarks, VoxWM cuts long-horizon revisit LPIPS by 76%-81%, retains 100% of live structural edits after extended excursions, and improves off-screen dynamic evolution IoU by 3.4x-4.4x, with component benchmarks confirming strong evolution stability, coherent 3D completion, and drift-free rendering. These results highlight explicit external 3D state paired with modular neural operators as an effective, promising design for persistent, self-evolving world models.
