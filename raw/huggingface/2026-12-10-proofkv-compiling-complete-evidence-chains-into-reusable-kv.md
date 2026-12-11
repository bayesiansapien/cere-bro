---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14415
url: https://huggingface.co/papers/2612.14415
arxiv_url: https://arxiv.org/abs/2612.14415
date: 2026-12-10
---

# ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA

KV-cache eviction and prompt compression decide what a long-context model keeps by scoring tokens, chunks, or heads one at a time. Multi-hop questions break that assumption: the answer needs every link of an evidence chain. On MuSiQue, SnapKV keeps 90.5% of gold-evidence tokens across its caches yet answers at 14.3 F1: no cache holds a complete chain. ProofKV reads a document once into a reusable evidence index, composes evidence chains for each question with a small scorer, and prefills the decoder only over the chains that fit a KV-byte budget. On a held-out MuSiQue test (n=500), 46.0% of questions keep a complete gold chain at 512 tokens, against 27.0% when the same scorer ranks spans independently. On five structured-evidence QA tasks with two decoders and exact 128/256/512-token caps, ProofKV is the best compact method in every cell: +13.32 F1 over same-scorer independent ranking and +19.33 over LLMLingua-2 at identical token counts; the gains hold on a 14B decoder. Removing one link at equal bytes costs 10.6-15.6 F1 across MuSiQue, HotpotQA, and 2WikiMultiHopQA. Reusing the index across queries makes end-to-end serving 1.16-1.84x faster than full context.
