---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.160364+05:30
arxiv_id: 2612.26249
url: https://huggingface.co/papers/2612.26249
arxiv_url: https://arxiv.org/abs/2612.26249
date: 2026-12-17
---

# Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing

Consumer dual-fisheye panoramic cameras have made panoramic capture widely accessible, yet existing pipelines typically require stitching images before passing them to separate downstream models, each of which must independently handle the inherent panoramic properties (horizontal continuity and geometric distortion). Although some panoramic models support multiple tasks, they rely on stitched equirectangular projection (ERP) inputs, leaving dual-fisheye stitching as a separate step, and cover limited types of tasks. We present Lorikeet, which incorporates panoramic photography tasks like stitching, and further bridges panoramic perception and editing, making it the first multimodal model to unify 13 tasks in the panoramic community. The model unifies panoramic vision tasks through prompt-guided generation on an ERP canvas and supports panoramic language tasks through view-consistent text generation across spherical orientations. Beyond unifying these tasks, Lorikeet extends input format to camera-native, unstitched dual-fisheye views while remaining compatible with a single ERP image. All tasks and both input formats share the same framework, without task-specific output heads or adapters. We also build a panoramic multi-task dataset for joint training. Our results on the constructed test set and public benchmarks demonstrate competitive performance compared with the specialized models. To promote the development of the panoramic community, we will release the code, model, and dataset.
