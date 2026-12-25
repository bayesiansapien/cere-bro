---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.28568
url: https://huggingface.co/papers/2612.28568
arxiv_url: https://arxiv.org/abs/2612.28568
date: 2026-12-24
---

# What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026

Public sources read the address tag utm_source=chatgpt.com on a visit as a sign that ChatGPT used the page as a source, or as proof that the link came from a ChatGPT answer. We tested whether ChatGPT added the tag to the links it displayed in conditions fixed in advance, using clicks we made ourselves on one small, new website in December 2026, with each plan written to a timestamped repository before its first ask. On ChatGPT's web app (signed in, free plan), every click on the link in an answer that had opened our page arrived with the tag and no referrer (20 of 20; exact 95% interval 83% to 100%). The tag is part of the link's address: a link copied out of the answer kept it (10 of 10), as did the link on a shared-chat page in the owner's browser (3 of 3). When we pasted a full address into the chat and asked for it back, the returned link carried the tag in 5 of 5 asks in each of three arms (48% to 100% each): pages ChatGPT's agent had requested eight days earlier, pages with no matching request from ChatGPT-User, OAI-SearchBot or GPTBot in the available CDN logs, and addresses that answer 404. The same address in our own message carried no tag. So a tagged visit was not sufficient on its own to establish that ChatGPT cited the page or that its agent requested it; and since anyone can add the tag, it does not establish that ChatGPT displayed the link either. In the same setup, clicks from Claude's web app carried neither tag nor referrer (0 of 20 and 0 of 15 in two runs), and clicks from Perplexity (10) and Gemini (9) carried a referrer and no tag. All results are counts from one site, one account per assistant, one automated browser and a few days, and are descriptive.
