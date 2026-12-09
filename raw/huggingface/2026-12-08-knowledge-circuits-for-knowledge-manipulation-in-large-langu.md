---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.09775
url: https://huggingface.co/papers/2612.09775
arxiv_url: https://arxiv.org/abs/2612.09775
date: 2026-12-08
---

# Knowledge Circuits for Knowledge Manipulation in Large Language Models

Knowledge editing aims to update the factual knowledge of large language models (LLMs) without full retraining, while preserving unrelated knowledge and general capabilities. Recent methods inspired by the 'FFN-as-memory' view have achieved promising results on single-hop factual editing. However, their edited knowledge often fails to generalize to downstream reasoning scenarios, particularly multi-hop questions that require the updated fact to be composed with other pieces of knowledge. In this paper, we study knowledge editing from a circuit-level perspective. We argue that factual knowledge should not be understood solely as localized FFN memories, but rather as computations supported by distributed circuits involving information extraction, routing, and integration. Our analysis of knowledge circuits reveals that FFN-centered editing methods may update local associations without ensuring that the new knowledge is accessible to the reasoning pathways that depend on it. Motivated by this finding, we propose CaKE+, a continual editing method that incorporates circuit-level constraints into the editing process. CaKE+ first constructs circuit-aware data aligned with the model's multi-hop reasoning procedure, and then identifies batch-level critical circuit components to guide constrained parameter updates. Experiments on continual editing benchmarks demonstrate that CaKE+ substantially improves the use of edited knowledge in multi-hop question answering, while maintaining locality and general capability preservation. These results indicate that mechanistic interpretability can serve not only as an analysis tool, but also as a principled basis for designing more reliable knowledge editing methods.
