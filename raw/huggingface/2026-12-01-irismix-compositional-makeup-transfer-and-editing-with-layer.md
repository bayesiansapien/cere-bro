---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.652548+00:00
arxiv_id: 2611.35956
url: https://huggingface.co/papers/2611.35956
arxiv_url: https://arxiv.org/abs/2611.35956
date: 2026-12-01
---

# IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion

Makeup design involves combining references, refining individual parts, and revisiting earlier choices. Diffusion-based makeup transfer produces realistic results, but its flattened outputs keep no explicit makeup, so subsequent revisions may require another generation pass that can alter identity and accepted regions. We introduce IrisMix, which couples explicit makeup layers for editing with diffusion rendering for appearance adaptation. One diffusion transformer with dual LoRAs first decomposes each reference into a bare face and reusable color and coverage layers by triangulation matting. After layers from one or more references are aligned and composed on the source face that receives the makeup, the same transformer renders the composite, correcting compositing artifacts and adapting the appearance to facial geometry and scene illumination. Because occluders are layers too, glasses can be lifted off before transfer and restored afterwards. The rendered result is an editable layer over the source face, so color, strength and selected regions can be adjusted without resampling. When a change needs another render, IrisMix recomposes cached layers on the source face instead of editing previous outputs. To train the decomposer and renderer, we construct LayerBeauty, which pairs portraits with explicit compositing layers: bare-first synthesis gives independent bare targets for everyday makeup, and makeup-first synthesis keeps intricate artistic designs. The decomposer beats layered and non-layered methods; composing its layers alone preserves identity best on three transfer benchmarks, and rendering further improves design fidelity. IrisMix decomposes and renders a full look in under 4 s, and over repeated edits it drifts far less in never-edited regions, enabling interactive and personalized makeup design.
