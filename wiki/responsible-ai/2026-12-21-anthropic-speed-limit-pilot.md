# Anthropic reports its first 14-day "speed limit" on AI self-improvement

**TL;DR:** On Nov 30 Anthropic announced a pilot waiting period: a new frontier model could be used for safety work but not for capabilities research for 14 days. It finished the first one (the model it calls Model 8, training done Dec 3) and published results. Preliminary numbers: 0.3% of the new model's usage went to the paused kind of capabilities research, against roughly 12% for the previous frontier model in its first 14 days.

## Key points
- Motive: recursive self-improvement (AI building better AI, faster than humans can verify). A waiting period creates deliberate review time.
- Hard part: capabilities and safety work look alike, so over-restriction would slow the very work the pause protects. Anthropic designed a policy and a process to separate the two.
- Same week: Anthropic also published two technical overviews on how it trains and evaluates alignment (it scaled back inoculation prompting after finding little benefit) and "How AI is changing AI research" (the median researcher's spend on AI agents is about 100x January's; 75% of analysis and building tasks run at human-as-manager level but only 14% of deciding tasks).
- Context: this sits beside the separate, contested announcement that its next Opus will refuse to help with LLM pretraining research. See [the research blocks](2026-12-19-anthropic-pretraining-research-blocks.md) and [the backlash](2026-12-20-research-block-backlash.md). The pilot is voluntary self-pacing; the block restricts outside users.

## How it relates to the wiki
- Gives the first measured number for how well a policy-level pause holds (0.3% leakage) after the earlier arguments were only proposals.
- OpenAI's oversight study (Codex made 16x more research design decisions in November than April; researchers answered 45% of attempted comprehension questions correctly) is the matching human-side evidence that oversight is the bottleneck.

Sources: [Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit) · [aligning Claude](https://www.anthropic.com/research/aligning-claude) · [How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research) · raw: `raw/labs/2026-12-22-103351-labs.md`
