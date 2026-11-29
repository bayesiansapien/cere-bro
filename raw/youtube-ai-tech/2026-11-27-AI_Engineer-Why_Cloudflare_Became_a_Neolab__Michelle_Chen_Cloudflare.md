# Why Cloudflare Became a Neolab (Michelle Chen, Cloudflare)

**Channel:** AI Engineer
**Published:** 2026-11-27
**Source:** https://www.youtube.com/watch?v=cYcYfM9Mvwo

## TL;DR
Cloudflare's Workers AI launched in 2023 betting that models would shrink and edge network latency would matter. Instead models scaled from **7B to roughly 3T parameters**, and Cloudflare reluctantly started serving Kimi, GLM and DeepSeek in **March 2026**. Then TypeSafe AI's **Jev (Sep 15, 2026)** created a "System One" category: non-autoregressive, single-forward-pass models that return typed decisions instead of text. Jev was closed, so Cloudflare cloned the paradigm. It had a first experiment running **3 days later**, trained over **one 48-hour weekend**, and shipped **four models in three weeks**: **Clef** (decisions) and **Clairic** (typed extraction from unstructured input), each with a flash variant. The thesis is LLMs as System 2 and cheap one-pass models as System 1 in the same agent loop. Small fast models bring the edge-latency story back.

## Key Takeaways
- **System One models:** one forward pass over program state plus a typed question, returning a typed answer with probabilities. No token-by-token decoding, so no reasoning trace and no free-text hallucination surface.
- **Clef / Clef-flash:** decision models for routing, escalation, tool selection and fraud/spam triage. Clef targets precision. Clef-flash is for hot paths where a request waits on the answer.
- **Clairic** (spoken as "Cleric" in the talk, spelled Clairic): extracts, computes, estimates and forecasts typed values from emails, Slack, tweets, web pages, support tickets and images, then returns schema-conformant JSON or null.
- **Demo (CI-failure triage agent, 40 tools, GLM 5.3):** Clef-flash prunes 40 tools to 10, Clairic pulls the PR number and the exact error from 300 to 600 log lines, and one LLM call does the action. Result: **5 LLM calls cut to 1, ~40K LLM tokens cut to 1.8K (~94% fewer), 17.2s cut to 9.2s, 72% cheaper**, same answer. This is a vendor-run demo on one task.
- **Strategic lesson:** a 16-year-old CDN became a model trainer because the missing primitive was closed-source. "Neolab" here means training narrow models that fit your infrastructure, not chasing the frontier.

## Architecture & Optimization Mechanics
- **This is LLM routing pushed below the model boundary.** Your routing work picks *which LLM* answers. System One models take whole sub-tasks (tool selection, slot filling, log triage) away from the LLM. The cost win comes mostly from **context shrinkage** (fewer tools in the prompt, distilled logs) and **fewer autoregressive round trips**, not from a cheaper model per call.
- **Why one forward pass matters for inference:** the cost is prefill only. That makes it compute-bound and batch-friendly, with no KV-cache growth over decode steps, and latency is set by input length. Jev claims **70 to 500 ms end to end**. These models are effectively classifier and regression heads on an LLM backbone, which is why Cloudflare could replicate them in a weekend: it's a fine-tune, not a pretrain.
- **Sizes:** Clef is reported at **27B** and Clef-flash at **9B**. Clairic-flash is also **9B**. Those are good targets for INT4/FP8 quantization and pruning, since output entropy is tiny (a typed field), so calibration is cheaper and accuracy loss is easier to measure than in open-ended generation.
- **Tool pruning in the request path** works as a learned retriever over the tool schema. It directly attacks the "40 tools every turn" prefill tax that agent harnesses pay.

## Grounded Context (Web Enrichment)
The timeline checks out. Jev launched **Sep 15, 2026** as TypeSafe's first "System One" model (early access, **$0.042/M input tokens**). Vercel said it reached more than **2x as many paid AI Gateway teams in 24 hours** as any prior launch. Cloudflare announced **Clef and Clef-flash on Oct 1, 2026** as open weights under **Apache 2.0**, API-compatible with Jev. Clairic followed on **Oct 19 to 20** as a preview at **$0.10/M input and no output charge**. An updated Clairic and Clairic-flash later went open-weight, and a Clef-omni variant added audio and video input with up to 2x faster decisions. Be skeptical of the claim that Clef "leads the Jev Decision Index" and beats Jev in 3 of 4 categories. It is Cloudflare's own evaluation, and TechJack noted that Jev's latency figures have not been independently reproduced either.

The talk leaves out the open-weights angle, which matters more for Amit than the Workers AI pitch. You can download Clef and Clairic and self-host them in vLLM next to your router. The "we were early, not wrong" framing is self-serving. Edge latency matters again only for sub-second System One calls, while the 3T-parameter LLM leg still runs in centralized GPU pools.

## Real-World Application / Actionable Step
- **Benchmark a System One pre-router:** put Clef-flash (9B, open weights) ahead of your LLM router as a tool-pruning and difficulty-classification stage. Measure end-to-end tokens, LLM call count and quality on an agentic eval, not just router accuracy.
- **Compression experiment:** quantize Clef-flash to INT4 (GPTQ/AWQ) and measure decision-probability calibration drift (ECE), not just accuracy. Single-pass typed-output models are a clean testbed for how compression affects calibration.
- **Replace log stuffing:** in any agent pipeline you run, swap "paste the full logs" for a Clairic-style extraction step and track the prefill-token reduction.

Sources: [Cloudflare blog: Introducing Clef](https://blog.cloudflare.com/clef-decision-models/), [Cloudflare changelog: Clef on Workers AI](https://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/), [InfoQ: Clef decision models](https://infoq.com/news/2026/10/clef-decision-models), [Cloudflare blog: open Clairic](https://blog.cloudflare.com/open-clairic/), [Unite.AI: Clairic launch](https://www.unite.ai/cloudflare-releases-clairic-its-first-system-one-extraction-model/), [Let's Data Science: TypeSafe launches Jev](https://letsdatascience.com/news/typesafe-ai-launches-jev-decision-model-889a38c0), [TechJack: What is Jev](https://techjacksolutions.com/ai-tools/typesafe/what-is-jev-typesafe-ai/), [Classmethod: Clef vs Jev](https://dev.classmethod.jp/en/articles/cloudflare-clef-overview/)
