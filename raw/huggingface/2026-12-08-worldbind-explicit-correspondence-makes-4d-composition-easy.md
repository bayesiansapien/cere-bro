---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11686
url: https://huggingface.co/papers/2612.11686
arxiv_url: https://arxiv.org/abs/2612.11686
date: 2026-12-08
---

# WorldBind: Explicit Correspondence Makes 4D Composition Easy

4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D composition that makes this correspondence explicit. Paired RGB and XYZ inputs make this correspondence explicit: RGB provides appearance, while shared world coordinates encoded as colors link guidance videos to reference images. We train the model on monocular videos alone with cross-time reprojection, which renders each guidance frame from content observed at other frames. This removes the copying shortcut and needs no authored controls or paired editing data. At inference, an LLM agent helps users author the 4D scene in Blender. One model performs six tasks, surpasses specialized methods on camera retargeting and motion editing, and outperforms standard fine-tuning with fewer training iterations. Our project website is https://worldbind.github.io/.
