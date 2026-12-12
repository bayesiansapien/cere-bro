---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16310
url: https://huggingface.co/papers/2612.16310
arxiv_url: https://arxiv.org/abs/2612.16310
date: 2026-12-11
---

# Into the Continuum: Efficient Semi-Continuous Diffusion LLMs

Continuous diffusion language models refine partially resolved token representations across denoising steps, but learning this generation mechanism typically requires substantial training. We present Semi-Continuous Diffusion Language Model (SC-dLLM), the first low-data conversion of pretrained autoregressive (AR) LLMs to blockwise continuous-state generation. Joint endpoint reconstruction and interior denoising adapt the same predictor to MASK inputs, continuous states, and clean-token context. SC-dLLM starts each block from discrete masks, refines unresolved predictions through stochastic continuous states, and commits confident predictions to discrete tokens. This semi-continuous process lets unresolved positions retain and revise partial denoising states while completed tokens provide context for further generation. The 7B conversion uses approximately 1.1B additional training tokens, about 1/41 of ELF's OpenWebText training budget. Across seven benchmarks spanning code generation, mathematics, instruction following, and knowledge-intensive QA, our 1.5B and 7B models achieve overall scores of 46.8 and 63.89, outperforming their AR initializers, AR fine-tuning controls, Fast-dLLM v2, and Fast-dLLM v2-FT. On HumanEval Plus and MBPP Plus, the 7B model outperforms Fast-dLLM v2 by 1.83 and 8.47 points while achieving 1.27times and 1.14times throughput, respectively. Code: https://github.com/xyangzhou/SC-dLLM & Model: https://huggingface.co/xyangzhou/SC-dLLM
