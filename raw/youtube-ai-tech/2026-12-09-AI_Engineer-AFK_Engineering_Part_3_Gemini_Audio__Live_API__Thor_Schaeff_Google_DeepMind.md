# AFK Engineering (Part 3): Gemini Audio and Live API, Thor Schaeff, Google DeepMind

**Channel:** AI Engineer
**Published:** 2026-12-09
**Source:** https://www.youtube.com/watch?v=G1vNAkHrKIQ

## TL;DR
A workshop tour of Gemini's audio stack for voice-driving agents: Gemini 3.5 Transcribe for speech-to-text, Gemini 3.8 Flash TTS and Flash-Lite TTS for generation, Gemini 3.8 Live (plus an Extended Thinking variant) for real-time speech-to-speech, and Lyria for music. The part that matters: Extended Thinking is a fast audio model in front with a slower text reasoner behind it, which is routing inside one conversation.

## Key Takeaways
- **Transcribe** offers verbatim and "smart" modes. Smart mode resolves self-corrections into what the speaker meant.
- **TTS** supports voices designed from a text prompt (saved as a voice ID tied to the API key) and voice replication behind a verbal consent check. Designed voices do not yet work with the Live models.
- **Live API** is a stateful WebSocket that takes text, audio and video and returns text and audio. Ephemeral tokens allow direct client connections with client-side tool calls.
- **Managed agents have no native audio.** You add it through skills, a script and an API key in the agent's Linux sandbox.
- **Speaker's own verdict:** for enterprise use, the cascade (STT, LLM, TTS) is still often the better choice.
- Music: Lyria 3 Clip for fast 30-second clips, Lyria 3.5 for full songs.

## Architecture & Optimization Mechanics
- **Two-tier orchestration:** the native-audio model keeps the turn alive and delegates harder reasoning to a background text model. Tool and agent progress is streamed back and injected into the conversation as narration.
- **Quality is not preference:** in the blind voice-agent arena shown, turning on extended thinking lowered human preference Elo. The speaker attributes this to orchestration. A router scored only on task accuracy would pick the wrong tier for conversational use.
- **Cascade vs. speech-to-speech:** the cascade gives per-stage evals, observability, guardrails, response rewriting and independent model swaps. S2S gives fluidity, accent and slang handling and natural turn-taking, but is harder to inspect, and tool-call reliability tooling lags.
- **Cost:** about $3 per million input and $12 per million output audio tokens (about $0.005 and $0.018 per minute at 25 tokens/s). Each turn re-bills the session context, so long calls cost far more than the headline rate. One blog estimates about $0.062/min for a 10-minute call.

## Grounded Context (Web Enrichment)
Google released 3.8 Live and Live Extended Thinking on September 15, 2026, and the [Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog) lists them and the 3.8 TTS models as generally available. Secondary coverage quotes [3.5 Transcribe](https://itdoeswhatnow.com/m/2026-09-15-google-ships-gemini-3-8-live-voice-models/) at 4.0% word error rate streaming and 2.6% non-streaming. [Pricing figures](https://www.cekura.ai/blogs/gemini-live-api-pricing) come from third-party writeups. I could not verify the leaderboard scores against the benchmark owner.

The talk may already be dated. Several secondary sources describe a [Gemini 4 Live preview](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x) at the same token prices with much lower latency. The speaker also notes the benchmark slides may be stale.

## Real-World Application / Actionable Step
- **Routing experiment:** treat "answer now" vs. "delegate to reasoner" as a learned gate. Features: query difficulty, expected tool latency, silence budget. Optimize task success and user preference jointly.
- **Measure** cost per completed task against turn count, since context re-billing dominates. Test context truncation or summarization.
- **Default to a cascade** where you need per-stage evals or want to slot in compressed or self-hosted models. Use Live only where conversational feel is the product.
