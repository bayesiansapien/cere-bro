---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14592
url: https://huggingface.co/papers/2612.14592
arxiv_url: https://arxiv.org/abs/2612.14592
date: 2026-12-10
---

# ReDefiNER: Rule-Defined Named Entity Recognition

In real-world entity extraction, the entity types, the span boundaries and the way overlapping types are resolved differ from one application to another, and they keep changing as the requirements change. In this work, we present ReDefiNER, a 0.8B-parameter non-generative model which extracts and labels exact character spans as per a plain-English rulebook consisting of entity types with one-line descriptions, numbered rules, precedence rules and exclusions. A Qwen3.5-0.8B backbone encodes the rulebook once, with a marker after the section of each type, and its states are reused for all subsequent texts. Each input text is given twice, so that under causal attention the second copy has seen the complete text; a span head scores all spans of up to 16 tokens in this copy, and a label head matches every span with the marker states. The rulebook can be edited at inference time without changing the weights, though how well a rule is followed depends on the rule. With GoLLIE's guidelines converted into rulebooks, ReDefiNER obtains an unweighted mean F1 of 59.8 over GoLLIE's 13 NER datasets, as against 58.1 reported for GoLLIE 34B. Since the test scores of the seven CrossNER and MIT sets were used while selecting the released checkpoint, we also report the other six sets separately, where ReDefiNER gets 48.0 as against 55.7. With rulebooks revised on development data, the 13-set mean goes up to 67.9 with the same weights. Rules which go against common entity-type associations, for example "only revenue amounts, not every amount", often failed in our experiments. The weights, code and all rulebooks used in this paper are released under Apache-2.0.
