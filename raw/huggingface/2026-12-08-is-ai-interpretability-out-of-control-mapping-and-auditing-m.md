---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10031
url: https://huggingface.co/papers/2612.10031
arxiv_url: https://arxiv.org/abs/2612.10031
date: 2026-12-08
---

# Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks

AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these best practices have been adopted in making interpretability claims more statistically rigorous. To address this, we organize this knowledge into an expert-curated taxonomy of claim types, method families and risks in interpretability research, paired with a growing library of published findings recommending family- and claim-specific controls to help address these risks. Building on this, we introduce \agentname, an LLM pipeline that extracts a paper's empirical claims, identifies risks that could undermine them, and recommends missing controls, grounding each recommendation in supported findings. Applied to 1{,}993 interpretability papers from eight major ML and NLP venues (2024--2026), \agentname detects that 59\% of papers are potentially missing at least one control whose outcome could challenge a central claim.
