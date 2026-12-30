---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.37636
url: https://huggingface.co/papers/2612.37636
arxiv_url: https://arxiv.org/abs/2612.37636
date: 2026-12-29
---

# Trust, but Countersign: Building the Laboratory Around Pathology Agents

When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To address this problem, we draw on the division of labor in a pathology laboratory, where the reader signs the report and the laboratory oversees the examination. Our environment, SlideTwin, records every view an agent receives. Across nineteen systems, correct negative answers rested on a median 1.6% of the tissue. Our agent-agnostic harness, Countersign, controls the survey order, examines flagged fields at high magnification, and returns disagreements to the agent for review. The agent signs and the laboratory countersigns. Under exchangeability, the 95% upper confidence bound on false certification for slides with macrometastases is 3.8% for any agent policy. On CAMELYON17, Countersign raised mean balanced accuracy across twelve agents from 49.3% to 63.7%. More broadly, across eight standard slide benchmarks, Countersign improved accuracy in 49 of 56 paired comparisons.
