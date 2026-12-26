---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.32186
url: https://huggingface.co/papers/2612.32186
arxiv_url: https://arxiv.org/abs/2612.32186
date: 2026-12-25
---

# ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM

Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls remain stable. Across nine hybrid families, we find that a zero initial linear state maps any boundary word to a shared sink key and a non-zero sink value. Carrying either short-convolution or recurrent state across an eviction seam erases this trigger and strips the boundary sink across layers. Because downstream recurrent layers also depend on that non-zero sink value, zero-value virtual sinks that work on pure Transformers still induce state drift in hybrid models. This diagnosis leads directly to ReSink, a training-free rule that evaluates only the boundary token from a zero linear state while passing prefix states to all subsequent tokens. ReSink uses no extra KV slots or special tokens, avoids RoPE drift on pinned sinks, and adds under 0.7% latency overhead. Across seven KV eviction policies, three sparse routers, long-video QA, and mid-CoT reasoning, ReSink consistently outperforms prior sink remedies without extra KV slots. It maintains stable perplexity and loop-free generation up to 1M tokens, and integrates directly into unmodified vLLM and SGLang to substantially improve valid goodput.
