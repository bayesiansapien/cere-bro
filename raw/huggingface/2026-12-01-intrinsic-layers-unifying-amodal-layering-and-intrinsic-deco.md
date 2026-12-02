---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.765266+00:00
arxiv_id: 2611.37846
url: https://huggingface.co/papers/2611.37846
arxiv_url: https://arxiv.org/abs/2611.37846
date: 2026-12-01
---

# Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion

Extracting editable object assets from a single image requires completing occluded regions, disentangling intrinsic properties, and removing object-induced background effects. Existing layering methods retain environment-dependent appearance, while inverse rendering typically estimates visible-surface attributes without completing occluded object regions. To address these limitations, we introduce IntrinsicPairs, a Blender-rendered dataset pairing object-present and object-absent scenes with amodal intrinsic annotations. We propose IntrinsicLayers, a shared diffusion Transformer with material query conditioning that jointly recovers foreground, background, and complete intrinsic layers, including attributes of occluded object regions. The companion IntrinsicInsert model synthesizes edited assets in target backgrounds and is frozen to provide insertion-response supervision during extraction training. It handles transparent and emissive object interactions without explicit target-scene geometry or lighting, which conventional rendering of 2.5D assets typically requires. Experiments demonstrate physically plausible amodal foreground completion, object removal, and intrinsic decomposition for material editing and cross-scene reinsertion.
  Project page: https://cr-1201.github.io/IntrinsicLayers/
