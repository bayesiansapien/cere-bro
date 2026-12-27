# Get the most out of GPT-6.3 Astra

**Channel:** OpenAI
**Published:** 2026-12-24
**Source:** https://www.youtube.com/watch?v=0R96QvzoPfI

## TL;DR
A product tips video. GPT-6.3 Astra now processes video and audio natively, connects mixed file types better, has stronger front end taste and 3D generation, offers about 3x the included usage of 6.2 Astra on paid plans, and has a persistent mode in Codex that works for hours.

## Key Takeaways
- Native audio and video replaces the transcribe plus frame sampling pipeline, so tone, pacing and motion survive.
- Multi-file reasoning example: link a discount mentioned in a meeting recording to a revenue gap in a spreadsheet, and ask for shown calculations.
- Persistent mode iterates on its own, for example simulating thousands of game playthroughs to fix difficulty spikes.
- Usage guidance: give it your reasoning and sticking points, not just the task.

## Architecture & Optimization Mechanics
- No architecture details are disclosed. Native multimodality implies audio and frame tokens enter the model directly, which raises context length and prefill cost, so token budget and frame rate policy matter.
- Persistent mode multiplies tokens per task. Cost per solved task, not cost per token, is the routing metric.
- 3x usage suggests better serving efficiency or a pricing choice. The video does not say which.

## Grounded Context (Web Enrichment)
The model [launched 11 December 2026](https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/). [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode) confirms native audio-video and a persistent mode that can run up to about a day. API pricing is reported at $8 input, $0.40 cached input and $40 output per million tokens, unchanged from 6.2 Astra. Secondary reports claim leads over Claude Fable 5.2 and Gemini 4 Neon on most coding and professional benchmarks, but I did not retrieve primary scores, so do not rely on that.

## Real-World Application / Actionable Step
- Router: the 20x gap between cached and fresh input makes prompt cache hit rate a first class routing signal.
- Cap persistent mode by token budget and measure marginal gain per hour before adopting.
- Test native audio-video against your frame sampling pipeline on a small eval set.
