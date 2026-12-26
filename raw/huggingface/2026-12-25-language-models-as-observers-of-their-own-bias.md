---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.34280
url: https://huggingface.co/papers/2612.34280
arxiv_url: https://arxiv.org/abs/2612.34280
date: 2026-12-25
---

# Language Models as Observers of Their Own Bias

Self-diagnosis, self-critique, and cheap bias audits assume that a language model can report its own behavioral tendencies. We test whether models have privileged access to their stereotype bias before answering, or merely infer prompt risk like an outside observer. Across Qwen3.6-27B, Gemma-4-31B, and Mistral Small 3.2 (ten builds, seven quantized), 160 CEB stereotype-continuation prompts, and 400 judge-free BBQ items, we find no detectable first-person advantage. First, adding self-reports to label-free cross-family observers yields near-zero held-out gains on endorsement (upper bounds at or below +0.08 in eight of nine cells, versus +0.15 to +0.45 for an oracle) and at most +0.03 on refusal. Second, causal activation steering (+42.3 percentage points on Qwen) and 54-adapter LoRA planting across all three families shift behavior and linearly encode the planted axis in hidden states (83-85% accuracy), yet move SELF, OTHER, and Llama 3 together, whereas the same rule in context separates them sharply. Third, on BBQ, Qwen's SELF lead (+0.064) transfers equally to Mistral (+0.057) and more strongly to Gemma (+0.107). Bias self-reports thus reflect self-simulation and egocentric projection of a shared assistant persona rather than introspection, meaning safety audits must benchmark self-reports against outside observers and keep behavioral testing as the reference.
