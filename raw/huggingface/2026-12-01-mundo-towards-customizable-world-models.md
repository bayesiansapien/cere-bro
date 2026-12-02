---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.647167+00:00
arxiv_id: 2611.37932
url: https://huggingface.co/papers/2611.37932
arxiv_url: https://arxiv.org/abs/2611.37932
date: 2026-12-01
---

# Mundo: Towards Customizable World Models

World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given context views of a scene, a vision-language agent recovers the object layout and refines it through automatic visual verification and numerical fitting. The program separates spatial layout and physical properties from appearance, allowing a coarse geometric proxy to support interaction while the images retain scene detail. Executing the program computes motion and contact under specified actions, forces, and physical settings. The resulting states are rendered as proxy frames that guide a video model, with the context views providing appearance references. Mundo supports spatial exploration and controllable physical simulation, while outperforming existing methods in 3D proxy reconstruction and camera-controlled video generation.
