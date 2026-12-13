# Harness cost: less scaffolding costs more tokens, and agents now dominate token traffic

**TL;DR:** Three social-surfaced data points about who pays for tokens. All are secondhand X summaries, papers not read in full. Raw: `raw/twitter/feed/2026-12-13-morning-ranked.json`.

- **"The End of Harness Engineering" (EPFL and Apple, via X):** with GLM 5.2 on the same GPU for 24 hours, a plain agent (model plus read, write, bash) won a medal in 62.5% of MLE-bench competitions against 47.1% for the best hand-built harness. Search trees, debug roles and planners mostly hurt. The catch: the plain agent costs 6.2x more per run ($12.12 vs $1.95) because it keeps rereading its cache.
- **HarnessMM (Microsoft, recirculating):** saves agent decisions as a graph with simple checks ("file exists", "tests passed") and skips the model call when the next step is known. Claimed 96k to 11.6k tokens per task and 71% to 86% tests passed. First seen 10-27.
- **OpenRouter usage (via X):** agentic keys used 203T tokens in the week from 2026-11-23 against 24.4T for human keys (8.3x). Agents made 21% of requests but 86.2K tokens each vs 3.5K, with 94 input tokens per output token and over 90% of input read from cache.

## Reading
The two harness results point opposite ways on the quality side but agree on the bill: where the loop lives sets the token cost. The traffic stat means serving is now a cache-read business, which makes [KV cache](../inference-efficiency/kv-cache.md) reuse the central lever. Updates [agent harness engineering](agent-harness-engineering.md): the "harness shrinks" thesis now has a measured cost side (6.2x), while HarnessMM offers the cheaper opposite (more scaffold, fewer calls).
