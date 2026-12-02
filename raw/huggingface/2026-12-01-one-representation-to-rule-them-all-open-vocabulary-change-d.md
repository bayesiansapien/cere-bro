---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.769910+00:00
arxiv_id: 2611.34430
url: https://huggingface.co/papers/2611.34430
arxiv_url: https://arxiv.org/abs/2611.34430
date: 2026-12-01
---

# One Representation to Rule Them All -- Open-Vocabulary Change Detection from Text or Visual Examples

Open-vocabulary change detection (OVCD) aims to localise user-specified changes without retraining for predefined categories. Existing approaches typically rely on textual descriptions and combine separate models for region proposal, semantic recognition, and temporal comparison. This limits how target concepts can be expressed and makes detection dependent on several intermediate predictions. We introduce OVTSID3, a training-free framework that unifies region grouping, concept identification, and temporal comparison in the representation space of DINOv3. OVTSID3 supports two complementary modes of concept specification: zero-shot textual queries or one-shot visual prompting through a masked reference pair. OVTSID3 outperforms all prior training-free OVCD methods on two building and two natural-disaster benchmarks, raising the average F1 by 8.9 points. OVTSID3 also supports semantic change detection and achieves state-of-the-art on SECOND. These results demonstrate the flexibility of a unified representation for text- or example-guided change detection without task-specific model training.
