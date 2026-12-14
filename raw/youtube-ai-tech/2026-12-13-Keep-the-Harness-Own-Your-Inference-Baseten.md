# Keep the Harness, Own Your Inference (Francisco Javier Arceo, Baseten)

**Channel:** AI Engineer
**Published:** 2026-12-13
**Source:** https://www.youtube.com/watch?v=8qaJcrhTraA

## TL;DR
The frontier labs' APIs (OpenAI Responses API, Anthropic messages threads) have turned into stateful, server-side agent runtimes. Arceo argues open source must replicate that layer, and shows a vLLM "agentic API" that serves Claude Code and Codex CLI against open-weight models with server-side tool calls.

## Key Takeaways
- Agent loop spans two runtimes: client harness (executes edits, shell) and server (tool calls, compaction, search).
- Responses API is stateful: websocket sessions, only the marginal turn payload is sent, response IDs carry state. Anthropic reportedly adopted a similar pattern last week.
- The "inference" call hides a stack: Conversations API (branch and chain), server-side compaction (RL-trained at closed labs), Files and vector stores (hybrid keyword plus vector search with rerank), file search (managed RAG), shell, skills and containers APIs, image generation, memory (file search over past chats at start).
- Compaction and context management are moving from client heuristics to server-side RL'd behavior.
- Demo: vLLM agentic API on a DGX Spark (128 GB unified memory) with a pre-cutoff open model, forced web search through a search provider, results cited back into Claude Code. Compatible with SGLang and Dynamo, Ollama planned.
- Open-source needs observability, guardrails and sandboxes (NVIDIA OpenShell cited), and failure-mode telemetry. Hugging Face reportedly shipped LoRA modifiers for open models tuned to specific harnesses.

## Architecture & Optimization Mechanics
- Delta-only requests plus stable response IDs improve network efficiency and expose prefix and KV cache hints to the server, which is exactly what vLLM prefix caching wants.
- Server-side compaction creates a new response ID with a summarized history. It is a cache-invalidation event you must account for.
- Moving tool execution server-side removes client round trips and enables batched or parallel tool calls inside the serving process, an opening for scheduling work around decode.
- Harness-specific LoRA is a cheap way to close the gap between open models and a given harness's tool format.

## Grounded Context (Web Enrichment)
I could not find independent documentation of the vLLM agentic API project, and the Anthropic "messages threads" claim is unverified here, so treat both as the speaker's report. The trend is real: Factory (separate page) also stresses harness efficiency and self-hosting. Baseten has an obvious interest in selling the "own your inference" story.

## Real-World Application / Actionable Step
- Try the vLLM agentic API with your current open-weight models and measure tool-call success vs the hosted frontier model on your repos.
- Study stateful-session cache behavior: measure prefix-cache hit rate across compaction boundaries.
- Evaluate harness-specific LoRA on a small model as a distillation target for tool-calling formats.
