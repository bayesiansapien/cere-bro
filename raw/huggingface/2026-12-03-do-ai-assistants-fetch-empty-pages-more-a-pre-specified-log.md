---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.129453+00:00
arxiv_id: 2611.41860
url: https://huggingface.co/papers/2611.41860
arxiv_url: https://arxiv.org/abs/2611.41860
date: 2026-12-03
---

# Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site

When a person asks an AI assistant a question, the assistant may fetch a web page for that person and may then send the person to it. Site owners see both events in their logs, but to our knowledge prior studies count either crawler requests or referral traffic, not both on the same pages. We report an observational log study on glasp.co, a site of YouTube summary pages, covering tens of thousands of pages that ChatGPT's user-triggered agent (ChatGPT-User) fetched over four weeks (27 October to 23 November 2026). The analysis plan was fixed in a private, time-stamped commit before the outcome window; it is not a public registration and cannot be verified from outside. Three one-sided hypotheses were tested with Holm correction. H1, that empty and missing pages are re-fetched more than article pages, was not supported: the adjusted re-fetch rate ratio for empty versus article pages was 0.84 (95% CI 0.81 to 0.87). Exploratory checks show this gap is fragile (0.96 (0.94 to 0.97) with all fetches as the outcome; not statistically different from 1 (1.14, 95% CI 0.98 to 1.32) among pages with four or more pre-period fetches), so the data do not establish the opposite either. H2, that article pages receive more assistant-referred visits than empty pages, was supported: among served visits the ratio ranged from about 1.7 to 2.7 across measures (planned estimate 2.43, 2.22 to 2.66), and it is larger when requests stopped by the site's bot challenge are counted. H3, that more than 30% of fetched pages had no verified Bingbot or Googlebot crawl in the preceding 28 days, was supported (57.8%), but this measures how rarely these pages are crawled, not absence from the indexes. Pages were not randomized, so H1 and H2 are associations. The readout ran six days late, and the first three days were collected in one late run that may have lost rows; H2 and H3 should be read as exploratory.
