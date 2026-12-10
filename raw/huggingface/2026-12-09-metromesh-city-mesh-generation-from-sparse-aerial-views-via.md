---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13005
url: https://huggingface.co/papers/2612.13005
arxiv_url: https://arxiv.org/abs/2612.13005
date: 2026-12-09
---

# MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion

Reconstructing city meshes from aerial images typically relies on per-scene optimization, which requires dense observations and is repeated for every new city. 3D generative models learn a prior that completes unobserved regions from a single image, but they generate objects in a normalized space without metric scale. We present MetroMesh, which brings this prior to city mesh generation from sparse aerial views. It generates a city in overlapping chunks, first generating voxel occupancy from the input views, then a textured mesh within occupied voxels, and assembles the chunks into a complete mesh. Its main component, Masked Voxel Completion, trains the generative model to recover masked voxel tokens from the unmasked ones, so it learns to complete unobserved regions behind tall buildings. A geometry-anchored shortcut feeds the noisy latent and the observed geometry of every token to the decoder. Geo-Semantic Conditioning provides each chunk of a fixed metric size with a point cloud and image features aggregated from the input views. We train on real aerial images paired with city meshes, supplemented with synthetic data from public city models. On three cities unseen during training, MetroMesh reduces the Chamfer distance by 26-66% over the best baseline per city in the extremely sparse setting, and its distilled variant runs 1.2-2.0x faster than 2DGS.
