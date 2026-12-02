---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.651589+00:00
arxiv_id: 2611.40922
url: https://huggingface.co/papers/2611.40922
arxiv_url: https://arxiv.org/abs/2611.40922
date: 2026-12-01
---

# Adversarial Procedural Modeling: Learning Programs for Building Interiors

We propose Adversarial Procedural Modeling (APM): a framework in which a Generator Agent uses a language-model backend to write and revise a reusable probabilistic program rather than construct each 3D scene through individual placement instructions. The generator runtime executes the probabilistic program via an interpreter and can generate a wide variety of scenes through random sampling. A separate Discriminator Agent writes code that checks generated batches of 3D scenes against constraints and reference statistics, and provenance records trace each failure back to the source line that produced it. The language-model cost is paid once, during development. We demonstrate a realization of this principle for generating building interiors. Generation proceeds from a task specification through an architectural program (a semantic graph), architectural layout, furniture placement, and asset placement. Our results show large improvements in layout quality and generation speed. Compared to Infinigen Indoors, 70% of users prefer our results in a blind pairwise comparison, while our generation speed is 450x faster.
