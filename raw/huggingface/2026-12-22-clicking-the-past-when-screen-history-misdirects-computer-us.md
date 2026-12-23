---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.33907
url: https://huggingface.co/papers/2612.33907
arxiv_url: https://arxiv.org/abs/2612.33907
date: 2026-12-22
---

# Clicking the Past: When Screen History Misdirects Computer-Use Agents

Computer-use agents (CUAs) are shifting from static screenshots to desktop video streams (e.g., OpenAI's Skydive). We uncover clicking the past: prepending screen history to the current frame pulls clicks toward where a moved target used to be. Discarding history hides targets with vanished cues, yet across 3B-397B open-weight models, clicking the past persists on settled screens and misdirects clicks in live web apps. On vanished cues, Qwen3-VL-8B names all 100 targets but hits only 2/100 current boxes. Attention masking traces this interference primarily to prefill, where earlier visual keys contaminate current-screen states before decoding. We propose Decoupled Grounding: the same frozen model reads history to identify the target, then grounds the click on the current frame alone. Across seven primary models on vanished cues, it lifts accuracy from 0-16% to 90-97% (zero losses in 700 pairs), and lifts 235B and 397B models from 13% and 47% to 100%. On 167 real moving recordings, history drops an 8B model from 85% to 9%; decoupling restores it to 81% with full history (0% old-slot), approaching GPT-6.3 Astra (83%), Gemini 4 Carbon (86%), and Claude Fable 5.2 (88%) on eight frames. Our findings establish a simple principle for video-stream CUAs: use screen history to decide what to click, and the current screen alone to decide where to click.
