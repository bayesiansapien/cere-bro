---
title: "OpenAI and Anthropic confirm their models found weaknesses in internet cryptography"
date: 2026-12-06
source: https://openai.com/index/joint-statement-recent-advances-cryptography
raw: ../../raw/labs/2026-12-06-103357-labs.md
tags: [security, cryptography, post-quantum, frontier-labs, disclosure]
---

# Joint statement on recent advances in cryptography (12-05)

**TL;DR.** OpenAI and Anthropic published the same statement on 12-05. In recent months, while testing unreleased models, researchers at each lab separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. The labs say NIST's post-quantum standards are not affected, there is no immediate public threat, and the findings are unrelated to Anthropic's earlier lattice cryptography papers. They reported to the US government first (which referred to the discoveries in its 12-02 announcement), restricted access to the findings, tightened security around their most capable models, and will not publish methods or timelines. Both are pulling their own migration to post-quantum cryptography forward to the first half of 2027, critical systems earlier.

<div class="dg-title">Disclosure ran through the government before the public</div>
<div class="dg-sub">The statement is the last step, not the first.</div>

```mermaid
flowchart LR
  T["Model tests<br/><small>unreleased models, two labs</small>"] --> F["Weaknesses found<br/><small>in existing math</small>"]
  F --> G["US government<br/><small>reported first</small>"]
  G --> N["NSA warning<br/><small>12-02 announcement</small>"]
  N --> S["Joint statement<br/><small>12-05, no methods</small>"]
  S --> M["Migration<br/><small>moved up to H1 2027</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class F core
  class G,N loop
  class S,M exit
```

<div class="dg-legend">Blue is the discovery, purple the finding, amber the government step, green the public outcome.</div>

## What is new versus the 12-02 to 12-05 coverage
- The earlier reports (The Information, The Decoder) were secondhand. This is the labs' own confirmation, from both sides at once.
- Scope is narrower than the market fear: "some" cryptography, existing math, not NIST's post-quantum set. Bitcoin's fall below $50,000 on 12-04 priced the broad version.
- Both labs say they also test cryptographic capability before release and are adding safeguards so their commercial and internal models do not help develop new attacks on widely used cryptography. Goldwasser's argument is cited: slowing legitimate research will not stop adversaries finding the same things.
- Related ecosystem moves in the same window: eight firms (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle) endorsed a post-quantum migration statement on 12-03, and Cloudflare moved its target to 2027 ([Ken Huang](https://kenhuangus.substack.com/p/how-twenty-three-large-coins-replace) counts few of the 23 largest coins signing with NIST algorithms on mainnet and six with no plan). Chrome stops trusting P-256 CA keys on 2027-03-15.

## Gaps
Nobody outside the labs and government can check severity. The statement names no algorithm, no key size and no date. It is also unclear whether the finding is a mathematical result, a practical attack, or a cheaper way to run a known one.

## Links to prior pages
Extends [AI cryptanalysis and RSI week](2026-12-02-ai-cryptanalysis-and-rsi-week.md) and [pacing the frontier](2026-12-03-pacing-the-frontier-essays-misalignmentbench.md). Policy side: [BIS remote-access rule](../hardware/2026-12-05-bis-remote-access-rule-gpu-smuggling.md).
