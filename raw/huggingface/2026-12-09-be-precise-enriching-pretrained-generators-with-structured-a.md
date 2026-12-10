---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.08204
url: https://huggingface.co/papers/2612.08204
arxiv_url: https://arxiv.org/abs/2612.08204
date: 2026-12-09
---

# Be Precise: Enriching Pretrained Generators with Structured Attribute Control

Modern generative models increasingly emphasize open-ended control through natural language. Yet, many real-world applications demand a different capability: the ability to precisely generate content according to a well-defined set of domain-specific attributes. Achieving such control requires learning how numerical measurements and categorical labels manifest visually, as well as how their interdependencies shape the generated content. To this end, we propose a lightweight conditioning framework that enriches pretrained generators with domain-specific attribute control. Our unified attribute encoder guides a generative backbone through complementary pathways of global feature modulation and fine-grained attribute-level cross-attention. Extensive experiments across diverse domains, including 3D chest CT synthesis and satellite image generation, demonstrate substantial improvements in generation quality and attribute adherence over text-only conditioning. Moreover, we demonstrate the downstream utility of our approach by using attribute-controlled synthetic CT volumes to augment training data and improve clinical screening performance.
