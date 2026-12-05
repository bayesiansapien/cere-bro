---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05410
url: https://huggingface.co/papers/2612.05410
arxiv_url: https://arxiv.org/abs/2612.05410
date: 2026-12-04
---

# Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech

Most text-to-speech systems are trained on read speech and sound like it: even, clean and a little too perfect. People talking to each other pause, hesitate, speed up and change pitch, and these habits are learned most easily from conversation, which rarely comes with transcripts. We present Caesura, an English text-to-speech model built in two stages. First, a 515M speech language model is pretrained without any text on about 96k hours of conversational speech, as Mimi codec tokens. Second, the same model is taught to read: the script, a voice prompt and an optional turn of the other speaker are placed before the target speech in one sequence, and the model is fine-tuned on 7,053 hours of transcribed speech. New inputs start at zero, so fine-tuning begins exactly from the pretrained model. With equal reading budgets, starting from the pretrained model gives a validation loss 0.19 nats lower on the first codebook and 0.86 nats lower on the acoustic codebooks than starting from scratch, and predicted naturalness (UTMOS) 0.9 higher, although single takes are not read more accurately. We find that text normalisation, not phoneme input or model changes, fixes most reading errors on hard words; that the model reads with a tempo close to real speech and adds fillers on its own; and that the voice prompt is used strongly while the other speaker's turn is hardly used, so the reply does not yet take its manner from it. A manner level from calm to lively, with guidance at inference, sets how many fillers the model adds. On a 30-text comparison set, with the best of five takes chosen by a different recogniser than the scoring one and no manner level, Caesura reaches a word error rate of 0.016 (0.025 with a single take), against 0.014 and 0.002 for single takes of two commercial systems, at the same speaking rate. Code and weights are released under Apache-2.0.
