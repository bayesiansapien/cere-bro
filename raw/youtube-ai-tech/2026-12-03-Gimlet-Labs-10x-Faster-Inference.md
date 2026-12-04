# What Will You Build When AI Is 10x Faster? (Natalie Serrino, Gimlet Labs)

**Channel:** AI Engineer
**Published:** 2026-12-03
**Source:** https://www.youtube.com/watch?v=5cLSqc4i3WY

## TL;DR
Gimlet Labs co-founder Natalie Serrino argues inference is nowhere near "fast enough". The median coding agent turn is **63 seconds** (June 2026 data), far past the **~10 s** threshold where humans context-switch. Speed and throughput sit on a Pareto frontier because fast tokens cost more energy per token, and transistor scaling no longer pushes that frontier for free. Gimlet's answer is heterogeneous disaggregation: split one model across accelerator types (GPU plus SRAM-centric chips) so each stage runs on the silicon that suits it, which moves the frontier up and to the right even after network overhead. The pitch is credible and well-funded, but the talk is a vendor keynote with no hard numbers on the frontier shift.

## Key Takeaways
- **Latency psychology:** ~100 ms feels instant, ~1 s keeps train of thought, ~10 s triggers a context switch. Agents at 60 s+ per turn guarantee multitasking and lost focus.
- **Web-era analogy:** Amazon, Google, Yahoo and Bing all measured that **100 ms** of added latency cut engagement and revenue, and users did not fully return after the delay was removed. Expect the same expectation ratchet for tokens.
- **Fast vs many tokens is a real tradeoff.** Small batches give fast per-user tokens; large batches give throughput. With fixed power, you cannot have both on homogeneous hardware.
- **Heterogeneous split inference:** partition the model and run pieces on different accelerator classes. Claimed result: faster tokens at the same power, more tokens at the same speed, or both.
- **Amdahl's law hits agents next.** In her slide-editing agent turn, **80%** was inference and **18%** tool calls. At 10x faster inference, tool calls become **67%** of wall time. Tool execution is the next bottleneck nobody has optimized.
- **Kernel/inference optimization is a verifiable task,** so agents can drive self-improvement loops. Gimlet runs "recursive self-optimization" using telemetry from datacenter to model layer.
- **Online agents, not just async ones.** Demo: a security agent monitoring uploads catches a real node-tar path-overwrite exploit, but too late when slow. With ultra-fast inference it sits in the request path and blocks it.
- **Current state:** low hundreds of tok/s per user. She asks builders to design for 10k and 1M tok/s.

## Architecture & Optimization Mechanics
- **Disaggregation beyond prefill/decode.** Industry-standard disaggregation separates prefill and decode across GPU pools. Gimlet goes further: separate pieces of the model graph onto different silicon (GPUs for compute-bound parts, SRAM-heavy chips like Cerebras or d-Matrix for memory-bandwidth-bound decode). The payoff comes from matching arithmetic intensity to hardware.
- **Network overhead is the tax.** Activations crossing chip types add latency. The claim that it still nets a win implies the decode memory-bandwidth gain dominates. No per-layer numbers were shown.
- **Throughput/latency frontier** is the right mental model for serving: batch size, parallelism strategy (TP/PP/EP) and placement each pick a point. Hardware heterogeneity adds a new axis.
- **Tool-call latency** becomes the dominant cost once decode is fast. Relevant optimizations: parallel tool calls, speculative tool execution, caching tool results, colocating tools with inference.

## Grounded Context (Web Enrichment)
Gimlet is a software and orchestration company, not a chip maker. It raised an **$80M Series A** (Menlo, March 2026) and a **$300M Series B at a $3B valuation** led by a16z in September 2026, bringing total funding to **$392M**. Its platform maps agentic workloads onto NVIDIA, AMD, Intel, Cerebras and d-Matrix hardware, and it was a launch partner for Cerebras CS-4 in late September 2026. The "SRAM-centric accelerator" in the talk is almost certainly Cerebras or d-Matrix.

The thesis aligns with where the industry is going (Cerebras and Groq-style SRAM decode, NVIDIA's own prefill/decode split hardware), so the direction is sound. The weak spot is evidence: the Pareto chart was unreadable and unquantified, and the Snake demo is a vibes comparison. Treat "dramatically faster" as unverified until Gimlet publishes tokens/s per watt at fixed quality.

## Real-World Application / Actionable Step
- **Profile your agent turns** as inference vs tool vs human time. If inference is >70%, routing to faster small models or speculative decoding wins. If tool time is >30%, fix tools first.
- **Add latency as a first-class routing objective.** In LLM routing work, score candidates on quality, cost and time-to-completion. A model that finishes under ~10 s preserves user flow and may be worth more than a marginally smarter one.
- **Research angle:** heterogeneous placement is a compression-adjacent problem. Quantized or pruned layers change arithmetic intensity, which changes which chip they belong on. A joint "compress and place" optimizer (per-layer bitwidth plus device assignment) is an under-explored paper.
- **For MoE:** expert FFNs are memory-bound at low batch. Test placing experts on SRAM-class hardware while attention stays on GPU.
