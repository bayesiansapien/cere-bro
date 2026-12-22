---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.29558
url: https://huggingface.co/papers/2612.29558
arxiv_url: https://arxiv.org/abs/2612.29558
date: 2026-12-21
---

# ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation

Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce ActionMeshV2, which animates a given 3D asset to follow the motion of a video, by building on generic VecSet latents of pretrained 3D generators. Our key insight is to factorize this 3D latent into a fixed identity, describing the shape of the asset, and a compact pose, given by a sparse set of explicit deformation nodes on its surface. Specifically, a learned decoupler extracts an identity from the latent, and, its counterpart, the coupler combines it with the nodes of any new pose to recover the latent of the animated asset. Animation thus reduces to generating pose sequences, with a motion diffusion model conditioned on the video and on the identity extracted once from the reference. This motion space is compact, with only 128 nodes per frame instead of thousands of latent tokens, and representation-agnostic, so that a single motion diffusion model animates both meshes and 3D Gaussians. Moreover, since the identity is never generated, it cannot drift, even on long sequences. On ActionBench, ActionMeshV2 outperforms prior work for both representations while being 11x faster than ActionMesh end to end, and improves over it by up to 23% on long sequences.
