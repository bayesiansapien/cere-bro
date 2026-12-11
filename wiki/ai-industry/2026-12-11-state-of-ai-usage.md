# LLM Gateway: the state of AI usage in 2026

[Report](https://llmgateway.io/blog/state-of-ai-usage-2026) (via [TLDR AI](https://tldr.tech/ai/2026-12-10)) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** One gateway's traffic, December 2025 to November 2026: open-weight models went from 4% to 70% of tokens but the three US frontier labs still answered 54% of requests. 88% of input tokens are now cache reads.

## Key figures
- Tokens grew 62x, requests 18x. Mean request went from about 5,900 to 20,000 tokens.
- Identified coding agents sent 59% of tokens from 7% of requests (about 163,000 tokens per request).
- Cached share of input tokens: 2% to 88%. Input to output ratio: 18 to 59.
- Independent providers served 94% of open-weight tokens, up from 9%.

## Caveats
A single vendor's traffic, shares and ratios only, with thin early months.

## Relation to prior pages
Backs the 12-07 serving-routing point that with 95 to 99% cached input, routing by cache match matters, and the KV selection papers of 12-11.

## Related
[kv-cache](../inference-efficiency/kv-cache.md) · [llm-routing](../ai-routing/llm-routing.md)
