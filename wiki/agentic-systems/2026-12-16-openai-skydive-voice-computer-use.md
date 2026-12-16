# OpenAI Skydive: voice-driven computer use at 10x+ speed (2026-12-16)

**TL;DR.** Skydive, launched 12-14 inside the ChatGPT macOS app, takes voice as a continuous audio stream, starts on step one while you are still describing step three, and draws overlays on screen. OpenAI says it is over 10x faster than its previous computer use (17x on the default tier and 26x on Fastest, per AI Breakfast's reading of the launch). Google answered a day later by opening background Computer Use in the free Gemini Mac app.

## Details ([OpenAI](https://openai.com/index/meet-skydive))

- Rollout: macOS, Pro users outside the EEA, UK and Switzerland, and Business Premium globally. Windows "soon".
- Allowance shared with ChatGPT and Codex: Pro 100 gets 5 hours a week, Pro 200 10, Pro 500 25 at Default speed or 2.7 at Fastest.
- Controls: moving the mouse takes control back, double Escape stops, review pauses before sending messages or permanent deletes. Mouse speed is adjustable.
- Reported by [AI Weekly](https://aiweekly.co): up to 300 clicks per minute at Fastest, and a probe watching the model's internal activity flags possible misbehavior for a second system to review. AI Breakfast reports OSWorld 2.1 accuracy roughly level with GPT-6.1 Terra's computer use while mean time per task fell from about 11 minutes to about 2.
- Google: [background Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) in the Gemini Mac app fills forms and edits photos without taking your screen or mouse.

## Relation to the wiki

- **Extends** [GUI agents](gui-agents.md): the bottleneck moves from accuracy to latency per action. Cost angle: the allowance table prices an hour of computer use directly, 2.7 hours at Fastest versus 25 at Default means Fastest costs about 9x per hour.
- Seen in several YouTube demos (Varun Mayya, WorldofAI). Early testers report it playing games too fast, and failing in 3D games.

Sources: [labs capture](../../raw/labs/2026-12-15-012722-labs.md), [AI Breakfast](../../raw/gmail/2026-12-15-newsletters.md).
