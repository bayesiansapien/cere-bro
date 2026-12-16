---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18685
url: https://huggingface.co/papers/2612.18685
arxiv_url: https://arxiv.org/abs/2612.18685
date: 2026-12-15
---

# Mosaic4D: Ray-Anchored 4D Mesh Generation

Generating high-quality 4D meshes from video, a key step toward building dynamic virtual worlds, requires a precise correspondence between each frame's image evidence and the generated geometry. Existing 4D generators generate the whole sequence in one canonical box, which costs resolution and quality under large translations and deformations. We introduce Mosaic4D, which generates every frame in its own tight box anchored on the frame's camera rays and solves for the placement of all boxes jointly, so the geometry always projects exactly onto its pixels while the frames exchange information implicitly in latent space. By design, this per-frame conditioning avoids inconsistent feature aggregation, remains valid under deformation, and enables single-image, multi-view and dynamic generation in one unified architecture. We further propose a novel box token from which the model resolves each frame's relative scale, which moves the box along its rays and recovers the object's relative depth; at test time, a ray-anchored box optimization places a tight box around the object. Mosaic4D generates high-quality 4D meshes and sets the state of the art on ActionBench and on our new, more challenging Mosaic4DBench with large deformations. Anchored in the input camera, Mosaic4D also generates 4D scenes by decomposing a single video into its static part and moving objects.
