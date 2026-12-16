# Delegation beats routers, Claude ships Auto, and decision models go frontier (2026-12-16)

**TL;DR.** Four routing results landed in one window. Perplexity says a strong model that delegates subtasks to a cheap one beat two automatic routers on agent tasks, at about half the cost of running the strong model alone. Anthropic shipped an "Auto" router for Claude Enterprise that picks Haiku, Sonnet or Opus from the first message of a chat. A laptop paper (CG-DIS) reports that prompt-based routers gain under 0.6 points over random routing for two models of the same family, and replaces them with a confidence gate. And decision models (models that return a probability for every option in one forward pass, with no generated text) now have frontier releases from Google and NVIDIA.

## Perplexity: collaboration, not routing

- Setup: Gemini 4 Neon led and delegated subtasks to DeepSeek V4.1-Flash, over 158 agent tasks ([The Decoder](https://the-decoder.com/perplexity-says-pairing-a-strong-ai-with-a-cheap-one-beats-automatic-model-routers-on-agent-tasks/)).
- The pair scored 53.1% at $3.32 per task. OpenRouter's Auto Router on the same two models scored 41.4% at $7.06, and TypeSafe's router 40.9% at $6.94. Gemini alone scored 53% at $6.32.
- Swapping roles (cheap model leads) fell to 33.5%, so the strong model has to lead.
- Caveats: one run each, and most of the savings came from Perplexity's own WANDR benchmark. On TerminalBench Science 0.1 the pair cost more than Gemini alone. Perplexity sells a routing product (Orchestrator), so this is an interested source.

## Claude Enterprise "Auto"

- Beta router that reads the first message and sets both model and reasoning effort: grammar fixes to Haiku 5.5, everyday work to Sonnet 5.5, multi-step or high-stakes work to Opus 5.5 ([The Decoder](https://the-decoder.com/claude-enterprise-gets-an-automatic-model-router-that-picks-between-haiku-sonnet-and-opus/)).
- A chat sticks with its first pick because switching mid-conversation forces the whole history to be reprocessed. Anthropic's own tests showed roughly flat total spend, slightly higher for organizations that had defaulted to Sonnet or Haiku. No accuracy numbers were given.

## CG-DIS: let the small model answer first

- [CG-DIS](https://arxiv.org/abs/2612.19911): on an RTX 5060 laptop with Qwen2.5-1.5B and 7B, prompt routers (including RouteLLM-BERT) gain under 0.6 points over random. CG-DIS answers with the small model and escalates only when its own answer probability falls below a calibrated gate.
- Result on 4,000 unseen questions: 60.3% of requests stay on the small model, energy down 40.8%, 45% faster, for 2.9 points of accuracy. It is 2.4 to 3.6 points more accurate than prompt routers, at 43 J per extra correct answer versus 61 to 79 J.

## Decision models become a product category

- [Gemini Decision 2](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/): ties for first on the Artificial Analysis Decision Index at 79, 120 to 170 ms end to end, $0.10 per million input tokens and $0 output. Google says more than 30 billion decisions have been scored through the API since last month.
- [Nemotron 3.5 Decision](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/): open 8B model, about 18 ms per decision on one RTX PRO 6000. NVIDIA says decision models reached over 20% of OpenRouter requests from mid-September to late October. Probabilities let an app hand low-confidence calls to a larger model or a person.
- [EfficientJev](https://arxiv.org/abs/2612.17597): option order biases prefill-based scoring. A binary balanced layout set cuts the needed permutations from K! to O(log K), with cross-layout KV reuse. 1.3 to 3.8x lower latency than prior work, and 8.5 to 156x lower than reasoning.
- Also in the window: Cloudflare's Clef 2 (open-weight decision model on Workers AI, $0.24 per million input tokens, output free) and Valen-Decision-1.5.

## How this relates to the wiki

- **Extends** the [three types of cost-aware routing (12-10)](2026-12-10-three-types-cost-aware-routing.md), which showed two routers with the same quality-versus-cost curve behave differently under different kinds of budget. That paper only covers dispatching a query to one model. Perplexity adds a different structure, delegation inside a task, and reports it beating dispatch.
- **Extends** [decision models, rerankers and the shared offset](2026-12-03-decision-models-rerankers-shared-offset.md) and [the 11-14 decision-model reliability result](2026-11-14-decision-models-reliability-depth-roles.md): decision models are now sold at frontier quality with the escalation use case named in the vendor posts.
- **Tension, open:** the Claude Auto router is exactly the per-query dispatch Perplexity says loses, and CG-DIS says prompt features barely beat random for same-family pairs. Anthropic's Auto routes across tiers where the prompt does carry signal (grammar fix versus multi-step), so the claims may not conflict. Nobody has run Auto against delegation.
- Concept page: [LLM routing](llm-routing.md).

Sources: [raw RSS](../../raw/rss/2026-12-15-the-decoder-claude-enterprise-gets-an-automatic-model-router-that-p.md), [labs capture](../../raw/labs/2026-12-16-103424-labs.md), [HF](../../raw/huggingface/2026-12-15-cg-dis-confidence-gated-dynamic-inference-for-energy-efficie.md).
