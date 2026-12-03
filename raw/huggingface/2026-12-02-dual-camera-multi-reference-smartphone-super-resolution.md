---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41664
url: https://huggingface.co/papers/2611.41664
arxiv_url: https://arxiv.org/abs/2611.41664
date: 2026-12-02
---

# Dual-Camera Multi-Reference Smartphone Super-Resolution

Modern smartphones increasingly target very high-resolution imaging through advances in both optics and computational photography. Telephoto cameras provide access to finer spatial detail, but only cover a restricted field of view. One way to extend this detail across a larger scene is to capture multiple telephoto views and stitch them together; however, stitching lacks a global reference for preserving consistent geometry and appearance. Conventional dual-camera reference-based super-resolution (RefSR) instead uses a wide-angle image as the reconstruction target and transfers high-resolution details from a telephoto image, but enhancement remains limited to their fixed overlap. We generalize this setting to multi-reference super-resolution, where a wide-angle anchor is enhanced using multiple telephoto observations covering its full field-of-view. We develop a guided smartphone capture and processing pipeline for these sequentially captured, unsynchronized references, which may differ due to perspective, parallax, exposure, and occlusions. The pipeline retrieves local telephoto references, transfers their details using a RefSR transformer, and applies generative restoration conditioned on the wide-angle anchor where reliable reference information is unavailable. We demonstrate the system with scans containing up to 36 telephoto images and produce full-frame outputs at resolutions up to 15Ktimes20K. Project page: https://dual-camera-multi-ref-sr.github.io/
