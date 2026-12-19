---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.09152
url: https://huggingface.co/papers/2612.09152
arxiv_url: https://arxiv.org/abs/2612.09152
date: 2026-12-18
---

# LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation

High-resolution text-to-image generation aims to synthesize images far beyond the training resolution of a diffusion model from a text prompt alone. Existing training-free methods either run a large backbone on the whole canvas, which leaves its trained token grid and pays quadratic attention at the target size, or fuse predictions over native-resolution windows. The latter keeps every call native, yet suffers from layout inconsistency, because each window sees only its own crop, and content-blind computation, because a clear sky and dense texture receive the same network depth. We observe that a higher resolution mostly adds detail to a fixed layout, and that a lower-resolution image already shows where this detail is needed, which suits a looped transformer: its shared blocks can run a different number of times per window, and extra loops refine texture rather than layout. We thus present LoopHR, a training-free sampler that generates high-resolution images with a compact frozen Looped-DiT, keeping every network call at its native resolution. To resolve layout inconsistency, a time-aligned reference trajectory supplies a shared composition through a resolution cascade, and decaying low-pass guidance holds the windows to it early in sampling while leaving the high frequencies free later. To resolve content-blind computation, detail-aware loop allocation lets flat windows follow the reference and gives the full depth only to windows whose loops have not converged. On Aesthetic-4K, LoopHR achieves a lower Patch-FID at 4K than training-free methods built on FLUX and SDXL backbones over ten times larger, while running faster with less memory.
