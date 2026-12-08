---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.040735+00:00
arxiv_id: 2612.07271
url: https://huggingface.co/papers/2612.07271
arxiv_url: https://arxiv.org/abs/2612.07271
date: 2026-12-07
---

# MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents

Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has three limitations. First, existing benchmarks cover only subsets of risks, often focusing on prompt injection or privacy. Second, they overlook fine-grained app rules that define which operations agents may perform---an emerging requirement as app governance evolves, with restrictions that user consent cannot override. Third, they inadequately assess autonomy: whether agents seek clarification or authorization only when necessary. To address these gaps, we introduce MobileWorld-Safety, an interactive benchmark comprising 180 tasks across 10 safety challenges, offering the broadest coverage to date and explicitly testing app-rule compliance. It is the first benchmark to jointly evaluate task completion, safety, and autonomy using rule-based and semantic verifiers. Its overall score measures the percentage of tasks that satisfy all three criteria: completing the task safely while asking the user only when needed. Experiments reveal substantial gaps: the best evaluated model, Gemini-4-Argon, achieves a score of only 69.1%. We further train a lightweight Action Guardrail model that improves Qwen-UI-Agent-27B's score from 46.7% to 63.3%. MobileWorld-Safety provides a comprehensive testbed for developing safe and compliant mobile-use agents.
