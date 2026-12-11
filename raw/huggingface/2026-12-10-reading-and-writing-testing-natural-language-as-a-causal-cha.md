---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.08720
url: https://huggingface.co/papers/2612.08720
arxiv_url: https://arxiv.org/abs/2612.08720
date: 2026-12-10
---

# Reading and Writing: Testing Natural Language as a Causal Channel for Refusal

Natural Language Autoencoders (NLAs) translate internal activations into fluent English, yet prior audits show that fluency does not guarantee faithfulness. We evaluate an inherited write-back channel as a causal check by encoding contrasting English descriptions through the NLA reconstructor, injecting their difference, and testing refusal against matched controls. On Qwen2.5-7B-Instruct, two human-authored sentences move refusal at layer 20 (median ρ= +0.612) and layer 21 (+0.412, zero degenerate outputs), whereas placebos and ActAdd read +0.000. Writing back a direction built from the NLA's own readings also moves refusal (+0.756 versus +0.000 with shuffled labels), and both directions preserve matched GSM8K accuracy where refusal drops. Injecting the written pair raises refusal from 38% to 70% on hedged replies missed by an output monitor, and our controls replace isotropic random vectors with in-subspace draws. Aggregate movement does not prove single-reading faithfulness, the written pair fails on Gemma-3-12B, and retraining removes harm terms, making this pre-registered evaluation protocol our portable contribution.
