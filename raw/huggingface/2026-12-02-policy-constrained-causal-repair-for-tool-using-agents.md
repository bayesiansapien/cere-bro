---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00565
url: https://huggingface.co/papers/2612.00565
arxiv_url: https://arxiv.org/abs/2612.00565
date: 2026-12-02
---

# Policy-Constrained Causal Repair for Tool-Using Agents

A tool call can follow every policy rule and still cause harm. After a payment times out, an authorized retry can charge the customer twice. We introduce Policy-Constrained Causal Repair, a guardrail that evaluates multi-step recovery plans rather than isolated calls. It discards any plan that can violate policy on any branch, uses randomized logs to bound all candidate risks simultaneously so guarantees survive selection, and enforces the closest certified plan across subsequent turns. Across exact environments, our certificates achieve a 0% false-certification rate, while plan enforcement prevents the 3.7times-7times risk violations of single-call approvals. On 600 paired held-out telecom episodes with ambiguous timeouts across five agents, our certified plans eliminate all 56 duplicate-write harms of the nearest compliant repair and raise safe completion from 72.8% to 80.7%.
