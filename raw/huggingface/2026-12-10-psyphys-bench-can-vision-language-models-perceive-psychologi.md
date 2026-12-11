---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13820
url: https://huggingface.co/papers/2612.13820
arxiv_url: https://arxiv.org/abs/2612.13820
date: 2026-12-10
---

# PsyPhys-Bench: Can Vision-Language Models Perceive Psychological and Physiological States from Faces?

Vision-language models (VLMs) are increasingly used to infer human states from video. These states show through different cues, from facial expressions of emotion to changes in pulse and breathing after physical exertion. Yet existing human-centric benchmarks focus on facial cues, leaving VLMs' ability to perceive the full range of human states untested. We introduce PsyPhys-Bench, a systematic evaluation of both kinds of cues: 10,110 test items from 21 public datasets that cover six facial and physiological signals, with physiological labels from contact sensors, and three states that depend on these signals. Across 31 VLMs, emotion and eye state are recognized well above chance and gaze partly, but physiological estimates do not follow the contact sensors (r leq 0.17), regardless of model size or thinking mode. States follow the same split: driver attention, which depends on gaze, is judged above chance in nearly every run, while recent exercise, which depends on heart rate, is recognized in almost none. Given the measured heart rate as text, three large VLMs do recognize recent exercise, so the failure lies in perception. The pulse and breathing are present in the input frames but are lost in the visual encoder, whose early layers suppress the small color change of the pulse, and no component before the language model compares neighboring frames. PsyPhys-VLM adds skin-color averaging and frame comparison alongside the encoder of a 2B VLM. On held-out datasets, it outperforms every evaluated VLM on heart rate (4.9 bpm mean error) and respiration, and it recognizes recent exercise from its own readings at 60.9% balanced accuracy, compared with at most 52.7% for the VLMs.
