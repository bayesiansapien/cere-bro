---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.647333+00:00
arxiv_id: 2611.40933
url: https://huggingface.co/papers/2611.40933
arxiv_url: https://arxiv.org/abs/2611.40933
date: 2026-12-01
---

# LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant

Streaming video assistants must follow ongoing user tasks and decide whether, when, and what to report as events unfold. These requirements differ from the query-driven generation paradigm of conventional vision-language models (VLMs), and recent approaches increasingly develop this capability through specialized streaming training. We revisit this trend and ask how far general-purpose VLMs can go without any additional training. We first provide a comprehensive analysis of the paradigm difference and of how these models behave when moving from query-driven responses to continuous proactive interaction. Our analysis shows that existing VLMs can already produce strong task-relevant answers, while struggling to translate this ability into reliable continuous interaction: their reports are not consistently shaped by user intent, task progress, and prior deliveries. Guided by this analysis, we introduce LiveCue, a training-free harness built from a few simple designs that organize the existing capabilities of frozen VLMs. LiveCue selects reusable interaction specifications according to user intent and commits each delivered response to task-appropriate state while pacing subsequent inference, guiding when to wait, respond, or provide an update. Without any training, LiveCue leads all compared streaming-trained models and agent frameworks on six proactive interaction benchmarks, and it improves consistently across three VLMs as the backbone becomes more capable. These findings show that general-purpose VLMs already hold much of what proactive interaction requires and lack mainly its organization; once organized, they form a strong and often overlooked basis against whicch the gains of specialized streaming training can be measured.
