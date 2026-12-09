---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.07983
url: https://huggingface.co/papers/2612.07983
arxiv_url: https://arxiv.org/abs/2612.07983
date: 2026-12-08
---

# ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimates can misrepresent the relative structure of partially occluded objects. We introduce ReGIC, a training-free framework that combines complementary priors from pretrained 3D object generation and monocular geometry estimation models. Reciprocal Geometry Guidance (RGG) uses object-relative depth to optimize the image features of a frozen scene refiner, and the refined geometry guides object regeneration in its scene context. Token Routing for Image-Layer Coupling (TRIC) reduces geometric disagreement across same-view images with different occlusion configurations. It routes corresponding tokens within a frozen encoder according to surface persistence, followed by one scalar alignment per image. Homography-based Rectification with adaptive framing aligns scene crops with the pixel-aligned generator's object-centered camera and accommodates observed geometry within its generation volume. On 80 3D-FRONT scenes, ReGIC improves geometric accuracy and achieves 97.31% source-view IoU and 84.48% stability. Across three AI-generated scenes and two captured SPIn-NeRF scenes, ReGIC also achieves the highest mean source-view IoU and physical stability among the seven methods evaluated on each set.
