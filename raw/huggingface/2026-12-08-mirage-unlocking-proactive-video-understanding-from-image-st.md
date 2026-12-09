---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11602
url: https://huggingface.co/papers/2612.11602
arxiv_url: https://arxiv.org/abs/2612.11602
date: 2026-12-08
---

# MIRAGE: Unlocking Proactive Video Understanding from Image Streams

A streaming video assistant must decide when to speak proactively, and remember what it has seen in the past in a memory-efficient manner. Learning when to speak or remain silent requires dense and fine-grained temporal annotation. To this end, we propose two complementary synthetic data generation pipelines which enable proactive behaviour when used as pre-finetuning: MIRAPIX turns existing image-text datasets into synthetic image streams whose answers and reply times are exact by construction, without the need for reannotation; MIRAVID uses VLMs to generate multi-turn dialogues for the full length of real videos with a modular ``narrate-then-discuss'' approach. To handle long contexts while keeping memory costs low, we convert existing VLMs to ingest the visual stream via cross-attention such that videos are attended one frame at a time; image tokens are thus never stored in the KV cache. We show that the model still carries past visual information through structural text tokens that tag every frame, such as the timestamps. Finally, we propose a standardized evaluation protocol for streaming models, unifying recent benchmarks while being more consistent with real deployment conditions. Our model family, MIRAGE, sets a new state of the art among streaming models on proactive and temporal grounding benchmarks, and is highly competitive on video understanding, across backbones from 0.8B to 9B parameters, while memory stays low over long streams.
