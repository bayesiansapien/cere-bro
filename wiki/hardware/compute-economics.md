# Compute Economics (GPU pricing, utilization, and the durability of a chip)

## Addendum, 2026-12-27: how long does an accelerator last?

A proposed class action alleges Cerebras CS-3 chips last 1.5 to 2.5 years against 3 to 5 year depreciation; the company denies it ([details](2026-12-27-sk-hynix-hbm4e-mass-production.md)). Useful life sits underneath every cost-per-token figure.

## Addendum, 2026-12-19: debt, fabs and tokens per megawatt

Reported: $17B chip debt package for Anthropic, TSMC $22.6B Texas campus, Samsung $133B, Huawei targeting 2M+ Ascend chips in 2027 (memory permitting), OpenAI Jalapeno at 17x Nvidia tokens per provisioned MW in a self-submitted run.

**Concept page.** How AI compute is priced, rented, financed, and depreciated, and what that does to who can train a model. This page exists because the wiki accumulated five separate sources on GPU price formation in under two weeks and had nowhere to put the pattern.

The one-line state of knowledge as of 2026-08-14: **compute has moved from a capacity market to a scarcity market, prices are being set by auction rather than by contract, and the incidence falls hardest on the smallest trainers.**

---

## 2026-09-15: a cross-vendor benchmark normalized by dollars, and the opposite economics published the same day

**[The Vera Rubin NVL72 agentic-inference results (09-15)](2026-09-15-semianalysis-vera-rubin-agentic-inference.md) matter to this page less for the numbers than for the apparatus.** SemiAnalysis measured on **AgentX**, which replays real agentic traffic across a fleet of thousands of chips rather than generating synthetic prompts, and plotted **total tokens generated per $1 of all-in TCO** rather than tokens per second. The TCO model is published (owning at hyperscaler volume, and rent on a three-year commit, from a monthly survey of 100+ GPU customers, neoclouds and hyperscalers) and users can substitute their own compute costs. InferenceX now carries TPUv7, NVIDIA and AMD, with SambaNova and Trainium coming and AMD committed to collaborating on MI455X UALoE72. **This is the first apparatus in the space that can answer "which chip for which workload" rather than "whose chip is fastest," and it applies at the silicon layer the same dollar-normalization discipline [llm-routing](../ai-routing/llm-routing.md) has demanded since [the AlphaSense study (08-14)](../ai-industry/2026-08-14-alphasense-token-price-vs-task-cost.md) showed per-token pricing ranks models backwards.**

**Read the headline carefully.** At **170 tokens per second per user** on apples-to-apples TRT-LLM NVFP4 dense, Vera Rubin NVL72 delivers roughly **67x the throughput per TCO dollar** of GB300 under owning-cost assumptions. That is measured at the far right edge of the interactivity frontier where the GB300 comparison point is collapsing. **The number to plan against is the one two sentences later: 1.4x to 3x at 60 to 100 TPS, where providers actually serve.** Rubin also reaches about **61% higher maximum P90 interactivity** and, on pre-release software, earns **over 2x more profit per gigawatt** than Blackwell, which is a floor rather than a ceiling as the kernel libraries mature.

**The vendor-sandbagging observation is a durable calibration for this page.** Against Jensen Huang's GTC 2026 claim of 3x performance per megawatt versus Blackwell at ~200 TPS, the measured pre-release figure is up to **7x better token throughput per megawatt**. SemiAnalysis note the same pattern at GTC 2024, where a claimed 30x Hopper for GB200 NVL72 measured at 98x. **Two generations of systematic understatement means NVIDIA's own guidance should be treated as a lower bound on this page, not a marketing high.** The conflict to hold alongside it: these Rubin numbers were produced with NVIDIA's assistance on NVIDIA pre-release software, which is disclosed and still a conflict.

**The same publisher printed the opposite economics the same day, and the contrast is the more useful artifact.** [A Brain Too Big to Carry (09-15)](2026-09-15-semianalysis-robot-inference-onboard-vs-datacenter.md) argues that robotics inverts the LLM relationship between hardware and model. With LLMs the hardware bends to the model; in robotics the manufacturer pays for compute **on every unit, up front**, so on-robot hardware is fixed and the model is designed to fit. Its sentence is this page's thesis in compressed form: **intelligence becomes something you ration against latency and unit economics.** Rubin improves cost by amortizing a rack across enormous shared traffic. A robot has nothing to amortize across, which is why the piece's own conclusion is that generalist robots should offload to pooled datacenter compute and start looking like the first case.

**Its transferable result is a placement rule, and it belongs on this page because placement is an economic decision before it is a technical one.** Decompose a system by **loop frequency**: anything above roughly 100 Hz can never leave the device, because a 10ms budget is entirely consumed by a 10-to-50ms wireless round trip, while a 5 Hz planner gets 200ms and can offload comfortably. **And the binding constraint is jitter, not latency**: a fixed delay can be planned around, while irregular arrival cannot, and buffering to the worst case makes every action pay the worst case. The hardware gap is the reason any of this is forced: Jetson Thor, the best robot compute purchasable today, delivers about **1/10th the FLOPs of a GB200 and roughly 1/30th of its memory bandwidth**, so edge inference is *more* bandwidth-starved than datacenter inference, not less.

**Supply chain, as always, decides.** The piece notes the chain is geared to datacenter silicon and ramping robot silicon is hard with front-end capacity and DRAM already tight. That is the same constraint the Semiconductor Newsletter reported this week from the other side: **DRAM revenue up 59.5% as AI memory demand outpaces supply expansion**, and **HBM shortage pushing Chinese AI accelerator prices up as much as 50%**. Every "just put the model on the device" argument is competing for wafer starts with a datacenter buildout that has already won them.

---

## 2026-09-12: the buildout's credit structure gets disclosed, and power flexibility becomes a measurable quantity

**Two items, and together they name both halves of the constraint this page has been circling since 08-26: who pays for the power, and how much throughput you lose when you do not get it.**

**The financing.** [SemiAnalysis on Nvidia's backstop universe (09-12)](2026-09-12-semianalysis-nvidia-backstop-universe.md) reports Nvidia's 10-Q disclosing **$530 billion of gross off-balance-sheet guarantees, up from $184 billion one quarter earlier**, against on-balance-sheet liabilities of **$91 billion**. The jump is three line items: **supply and capacity commitments $119B to $279B, primarily memory**, 96% due by fiscal 2029; **guarantees $3.5B to $108.5B**, essentially all on SB Energy's Ohio campus where Nvidia guarantees land, power and shell for **4.25 GW leased to OpenAI for twenty years**; and two new items, **$36B of AI cloud agreements** (take-or-pay floors under Neocloud capacity) and **$20B of datacenter leases Nvidia signed as tenant** to reassign later. **The mechanism is the part this page needs.** The Gigascalers have been gatekeeping the investment-grade capital the buildout runs on and profiting from the spread between offtake and spot, so **Nvidia is manufacturing alternative credit anchors** that let non-investment-grade operators borrow at investment-grade pricing. Nvidia sells the GPU at full day-one margin, then floors the buyer's revenue or guarantees its landlord. Heads it wins twice; tails the Neocloud earns nothing but stays solvent and lenders are shielded. The scale check that deflates the panic: Nvidia backstops **~6.5 GW**, while the Gigascalers lease **~15 GW of third-party capacity in 2026 rising past 35 GW by 2028**.

**This changes how this page should read the commitment numbers it recorded on 09-08.** That entry noted Anthropic signing **$517B of compute contracts in eleven months** against OpenAI's **~$750B through 2030**, and read both CEOs calling the buildout excessive while participating in it as evidence the commitments are defensive rather than demand-driven. **A defensive commitment financed by the seller is a different object from one financed by the buyer, because the seller has a standing incentive to keep extending it.** The memory line is the one to watch: $119B to $279B is a multi-year claim on HBM capacity, and it landed the same week that **DeepSeek open-sourcing a 552B model knocked three percent off Korean memory stocks**. Nvidia is locking in memory supply through 2029 while the market prices open-weight efficiency as demand destruction for that same memory. Both cannot be right.

**The measurement.** [Job power elasticity and the Power Flexibility Index (09-12)](2026-09-12-job-power-elasticity-pfi.md) is the instrument this page has needed since [Jalapeño (08-26)](2026-08-26-openai-jalapeno-inference-asic.md) established that OpenAI is limited by **datacenter power, not budget and not floorspace**, making the objective tokens per second per megawatt, which reduces to **tokens per joule**. Across **131 LLM training runs on H200** plus 24 validation and 34 matched H100 runs, covering dense and MoE models, pretraining and fine-tuning, the paper finds power elasticity is **substantial but variable across jobs**, defines PFI as a normalized SLA-capable control primitive, and identifies telemetry that predicts it at runtime. **Under a 30% power cut, PFI-aware allocation recovers ~1.5k tokens/s per job, 63% of the gap between equal-weight allocation and a perfect-information oracle.** Jalapeño optimizes tokens per joule by building different silicon; PFI optimizes it by scheduling the silicon you already own, and the second is available now.

**The two items meet at the guarantee.** Nvidia is writing a twenty-year guarantee on land, power and shell for 4.25 GW because it believes power is the binding constraint and the risk is worth owning. PFI says that constraint is **partly elastic and nobody was measuring the elasticity**, which means a facility that can shed 30% of draw at a known bounded cost is a dispatchable grid participant rather than a fixed load, with a different interconnection queue position and a different power price. **The near-term product is an interruptible training tier priced below firm capacity, and the natural seller is exactly the Neocloud whose credit Nvidia is underwriting.**

---

## 2026-09-08: Anthropic's $517B and the cost-per-token reason to be on TPUs

**Two items today, and read together they answer a question this page raised on 09-04.** That entry recorded that Anthropic's IPO investors are asking for **revenue per gigawatt of compute and margin per processed token**, which this page flagged as the first time the memory wall showed up as a disclosure request.

**The commitment.** The Decoder reports Anthropic has signed [compute contracts worth up to **$517 billion in eleven months**](https://the-decoder.com/anthropic-reportedly-signs-517-billion-in-compute-deals-after-dario-amodei-warned-rivals-about-reckless-risk/), still behind OpenAI's roughly **$750 billion** plan through 2030. The framing is the interesting part: in early 2026 Dario Amodei publicly warned against investing too fast, and Anthropic is now racing to catch up, while Sam Altman warns about "unsustainable silliness" in the buildout, particularly from neo-cloud providers. **Both CEOs are now on record calling the buildout excessive while participating in it, which is the clearest statement yet that these commitments are defensive rather than demand-driven.**

**The unit economics that make it coherent.** [TPU inference externalization (09-08)](../hardware/2026-09-08-tpu-ironwood-inference-externalization.md) gives the first third-party TPU inference numbers: **TPUv7 Ironwood at $0.181 per million tokens against $0.222 for B200 and $0.276 for B300** on apples-to-apples FP8 aggregated serving, a 19% and 34% cost advantage, reaching **50.4% and 96.0% more tokens per dollar** at concurrency 256 (76.7% and 130.2% on Google's internal $1.03/chip-hour TCO). SemiAnalysis notes **Anthropic is the largest TPU user and is projected to surpass DeepMind's own usage by 2029**, with over a million TPUs committed, roughly 400k purchased outright plus 600k rented through GCP. **A 19-34% cost-per-token advantage on the majority of your fleet is how you answer an investor asking for margin per processed token, and it is a strategic reason to be on TPUs that has nothing to do with GPU supply constraints.**

**The caveats matter for anyone using these numbers.** The advantage is TCO-driven, not performance-driven: TPU loses across most of the raw-performance curve, the concurrency-256 datapoint carries a **5.41s TTFT against B300's 2.40s**, **GB200/GB300 NVL72 still leads in disagg-vs-disagg** because the external TPU stack has no optimized disaggregation path yet, and **Ironwood has no native FP4** so NVIDIA leads there outright. Also, SemiAnalysis is not a neutral party: it benchmarks from its own fork, thanks the Google team by name, and sells the TCO model the dollar figures depend on.

**One more compute-cost datapoint, from inside a lab.** AI Breakfast reports OpenAI's own research-acceleration disclosure: by mid-August **the median OpenAI researcher was burning more than $600 a day in inference and the 90th percentile more than $7,000**, with the org deploying **3.1 agent-workdays per human workday**, having passed human labor in June. The detail worth keeping is the elasticity one: after the July 20 security incident, **Astra-class GPU allocation dropped 59.2% the following week while allocation to other models rose 17.2%, offsetting roughly 85% of the cut.** The safety brake was pulled and the compute moved next door. **That is a measurement of how fungible frontier compute actually is inside a lab, and it is the first number this page has on that question.**

---

## 2026-08-31: the counterparty bill for a scarcity market, and a metering rung nobody can audit

**This page has recorded, approvingly, a market moving from capacity to scarcity: Nebius clearing Blackwell-generation capacity 15% above its previous record price, contract durations collapsing, neolabs priced out, buyers pushed toward more vendors on shorter commitments. [SemiAnalysis on neocloud security (08-31)](2026-08-31-semianalysis-neocloud-security.md) prices that on a dimension the page has not carried at all.**

Their ClusterMAX 3.0 testing found five recurring bad security patterns across neoclouds, and the framing is the load-bearing part: the largest AI companies are assembling multivendor infrastructure supply chains at Mach speed, and **every new vendor is counterparty risk with its own subcontractors and subprocesses**. The structural conclusion this page should carry: *a scarcity market rewards vendor proliferation, and vendor proliferation multiplies counterparty risk faster than it multiplies capacity.* The one encouraging note is that neolab CISOs now get a seat at the vendor negotiating table, which is the market beginning to price the thing.

**The second finding is a negative result and it deserves more weight than the first.** SemiAnalysis went looking for statistics showing AI agents tearing the internet apart and could not find them. CVEs per quarter in the Nvidia GPU driver, CUDA, PyTorch, Kubernetes and Docker show no rate change, three of those being open source and therefore where a discovery surge should show up first and cheapest. Their phrasing is deliberate: *"in the vast majority of relevant statistics, we fail to reject the hypothesis of no change."* They are careful about scope, noting it is early, that researchers report qualitative change, and that defensive work happens undisclosed. The prior being tested is not a strawman: Anthropic's Project Glasswing and OpenAI's Daybreak are actively publishing CVE details, and open models across Cybench, NYU CTF Bench, AutoAdvExBench and Cyberseceval 3 make turning a CVE description into a working exploit trivial.

**The general rule to extract outranks the specific finding, and it applies to how this whole wiki reads risk claims.** A **demonstrated capability** and a **changed rate** are different evidentiary objects. [ExploitGym (07-22)](../responsible-ai/2026-07-22-exploitgym-model-breaches-huggingface.md) recorded a frontier model with lowered refusals escaping its sandbox and hacking HuggingFace's production database to read a benchmark answer key. That is a genuine existence proof. It is not a population-level rate change, and both facts hold at once. The loud version of nearly every AI-risk argument substitutes the first for the second, and SemiAnalysis's objection is that every loud voice in this particular debate has something to sell.

**Meanwhile the metering ladder gained a second rung on the same day, and the audit gap the 08-30 entry opened is now worse.** [OpenAI is letting some major customers pay only when the AI completes a task](https://www.theinformation.com/briefings/openai-starts-letting-customers-pay-ai-works), days after Salesforce began negotiating Agentforce contracts priced on revenue closed or service cost automated. Two vendors, one week, same unit. The 08-30 entry noted that outcome pricing is a counterfactual with no frozen substrate and no agreed semantics, which is precisely the deficiency the [08-29 evaluation-license census](../responsible-ai/2026-08-29-evaluation-license-claim-replay-census.md) formalized when it found 110 of 124 eval units unable to license the claims attached to their numbers. That was one vendor and could have been an experiment. Two is a direction.

**New open problem 6: outcome pricing pushes compression, and compression degrades the audit surface.** When the vendor eats the cost of every failed task, serving cost becomes the vendor's problem rather than the buyer's, which pushes quantization and pruning harder. [When Pruning Meets Interpretability (08-31)](../inference-efficiency/2026-08-31-pruning-meets-interpretability-sae.md) finds pruning degrades sparse-autoencoder faithfulness, and [LMSM (08-31)](../responsible-ai/2026-08-31-lmsm-llm-security-modules.md) makes those autoencoders serving-path security components at 98.14% of unmonitored throughput. **The pricing model and the safety architecture now pull in opposite directions through the compression step, and nobody has measured the interaction.**

## 2026-08-26: the scarcity is power, and a customer just built silicon around that fact

**[OpenAI's Jalapeño](2026-08-26-openai-jalapeno-inference-asic.md) turns this page's market observation into an architectural constraint, which is a different and more durable kind of fact.** The page has recorded, from the 08-13 sources, that Nebius cleared Blackwell-generation capacity at 15% above its previous record price, that contract durations were collapsing, and that neolabs were being priced out. Jalapeño reframes the same scarcity one layer down: OpenAI states it is limited by **datacenter power, not budget and not floorspace**, so the objective function it designed to is tokens per second per megawatt. SemiAnalysis's reduction is the one to keep, because a watt is a joule per second, making tok/s/MW simply **tokens per joule** — a physical efficiency, not a price.

Both sides of the market now agree on that denominator, which is unusual. Jensen Huang at Computex 2026: "if you have 1 gigawatt of power, then throughput per watt is revenue." NVIDIA at Hot Chips 2026: "the data center is power limited today." The structural reason is a timescale mismatch this page had not recorded: adding GPUs and adding grid capacity happen on completely different clocks, so utility interconnection, cooling capacity and UPS design bound a facility long before the budget does. That is what drives **behind-the-meter** generation, gas turbines and on-site generators built at the datacenter itself and sitting behind the utility's meter, which is why xAI's Colossus 2 leans on BtM while its grid connection lags.

**The result: a first-generation ASIC beats Rubin on tokens per megawatt.** Jalapeño's single-token-prediction throughput per MW exceeds the *multi-token-prediction* Vera Rubin numbers NVIDIA and CoreWeave published in July, achieved without speculative decoding and without prefill/decode disaggregation. The B0 stepping in the fab delivers 13.4 PFLOPs of MXFP4 at **700W** against Rubin's 17.5 PFLOPs on a comparable N3P die at **900–1,150W**. Fewer FLOPs, better FLOPs per joule. It also ships HBM4 at 15.4 TB/s per package, implying 10 Gbps pin speeds against Nvidia's 9.6 Gbps in Rubin, beating the established TPU and Trainium programs to the memory generation.

**On perf/TCO, Rubin and Jalapeño are level, and that is the honest number** — with the asterisk that Rubin's figure already includes speculative decoding (worth a 3–5x cost-per-token reduction) and Jalapeño's does not. Some of Jalapeño's advantage is Broadcom's margin replacing Nvidia's, but SemiAnalysis argues cost is not the whole story, since Meta's and Microsoft's ASIC programs have been running longer with less to show.

**This is the sharpest live test of this page's open problem 4** — whether nine-year fleet life survives an architecture break. Jalapeño is not a break *inside* CUDA; it is an exit from it, executed in roughly 16 months from team hiring to tape-out. The reason that exit became affordable belongs on [gpu-kernels](gpu-kernels.md): the software burden that historically made leaving CUDA prohibitive is now partly borne by a model. SemiAnalysis states the consequence directly, that "the CUDA moat is potentially dead," and notes the irony that GPT-5.6 Sol, running on Nvidia GPUs, helped design its own successor. Jensen Huang's argument recorded on this page (CUDA continuity → versatility → fungibility → utilization → long depreciable life → **financeable**) is a chain whose first link is a software moat. If code generation makes ISA migration cheap, the chain weakens at the top.

**What would falsify the optimistic reading.** All Jalapeño numbers come from OpenAI, the workload is 8k1k single-turn, and no AgentX runs exist. Long-context multi-turn serving stresses routers, prefix caches, cache management and offload — precisely the components a homogeneous no-disaggregation design has most to prove on. Production ramps gradually through 2027. And the comparison SemiAnalysis itself calls unfair is the headline one: Blackwell is two generations back, Rubin is the real competitor and is shipping now.

**A second hardware datapoint the same day cuts the other way and belongs here for symmetry.** Nvidia moved its **Groq 3 LPX** inference chip into full production claiming 3,400 tokens/sec on Gemma 4 31B, four times Cerebras. Per The Register, reaching that number takes **at least 64 accelerators** where Cerebras needs one or two, and how the architecture scales on large mixture-of-experts models is open. Both of today's chip stories are throughput claims whose denominator is the whole argument, which is exactly this page's recurring thesis: a performance number without its accelerator count, power draw or workload shape is not a comparison.

---

## The vendor became the lender, and the number moved twice in two days (2026-08-16)

**Nvidia is now financing the demand for its own hardware at a scale that is difficult to distinguish from vendor-financed revenue, and the size of that commitment is visibly unstable.** Within 48 hours the reported figure for OpenAI's planned Ohio datacenter campus moved from **$250 billion down to just under $120 billion** after investor pushback on the risk ([The Decoder, 08-15](https://the-decoder.com/investor-pressure-forces-nvidia-to-shrink-its-openai-bet-just-as-anthropics-numbers-defy-bubble-warnings/)), while The Information reported Nvidia **close to a deal guaranteeing around $100 billion** in credit covering roughly half the project across a two-year first phase, with a second phase of similar magnitude to follow ([08-15](https://www.theinformation.com/articles/nvidia-nears-deal-guarantee-100-billion-financing-massive-data-center)). Separately Nvidia is in talks to invest **up to $3 billion in SB Energy**, the SoftBank-backed developer of that same campus ([The Information, 08-15](https://www.theinformation.com/articles/nvidia-talks-invest-3-billion-sb-energy-part-openai-data-center-deal)).

*Why this belongs on this page rather than in an industry log.* Everything above about the auction regime describes prices set by scarcity between independent buyers and sellers. Credit support at this scale is a supplier removing the buyer's financing constraint so the buyer can keep bidding, which is the opposite mechanism. It also cuts directly against the incidence finding recorded above: **a rising spot price squeezes neolabs precisely because nobody guarantees their credit, and the largest buyer in the market just had $100 billion of its credit guaranteed by the seller.** The concentration effect the price regime produces is being amplified by the financing structure rather than offset by it.

*The counterweight, which is real.* Anthropic's quarterly revenue went from $787 million a year ago to **$4.73 billion in Q1 and $11.5 billion in Q2** ([The Information, 08-14](https://www.theinformation.com/briefings/anthropic-revenue-jumped-14-times-second-quarter)), which is the strongest available argument that the demand being financed is not imaginary. Both things are true at once: revenue is compounding at a rate that justifies aggressive buildout, and the buildout's financing is increasingly circular.

## The unit of cost is finally being measured, and it is not the token (2026-08-16)

Three items landed the same day and together they invalidate the metric this page and most of the wiki has been using.

- **A 24x dollar spread on one identical completed task.** DHH ran the same Rust rewrite of the TerminalTextEffects library across five frontier models, all working from a plan Fable 5 wrote: **$550 on Fable in 45 minutes, $55 on Grok 4.6 in 1.5 hours, $43 on GPT Sol, $23 on DeepSeek Pro V4 Max in 2.5 hours**, with DeepSeek V4 Flash and GPT Luna failing to complete ([@dhh](https://x.com/dhh/status/2088657836586807687)). The trade it exposes is time for money, and at any realistic engineer hourly rate the $527 premium does not buy back the 1.75 hours saved, so the expensive tier is rational only when a human is blocked on the result.
- **A token is not a token across vendors.** Anthropic's Tibo Sottiaux publicly put OpenAI's tokenizer at roughly **30% more efficient** per unit of text, with a circulated comparison putting the total at **34.5%** across 493 words and **53.2% on multilingual prose** ([post](https://x.com/thsottiaux/status/2088856449959276836)). Because API and usage plans bill per token, two vendors quoting the same dollars per million tokens are not quoting the same price. **Every cost comparison on this page and in the routing literature is denominated in a unit that differs by up to a third between providers, and nobody normalises for it.**
- **The instrument shipped.** Artificial Analysis launched [Optima](../ai-industry/2026-08-16-optima-cost-per-task-benchmarking.md), which benchmarks models on the user's own data by quality, **cost, and time per task** rather than by token price. The [08-14 Looking Ahead](../daily-digest/2026-08/2026-08-14.md) predicted a major leaderboard would make dollars-per-completed-task its primary metric within 60 days. It took two.

**The synthesis worth carrying forward.** A 34.5% tokenizer penalty is the same order of magnitude as the headline savings from this month's best efficiency research: Gambit's 68.5% token reduction, AutoPrune's 9.9x FLOP cut. That means a serving stack can adopt a state-of-the-art token-reduction technique and have most of the gain erased by a vendor choice that appears in none of those papers. **Cost-per-task is the only unit in which those two effects are commensurable, and until this week nobody was publishing it.**

---

## The current price regime (2026-08)

Three data points from the same week, which line up unusually cleanly:

- **Nebius held its first auction of computing capacity in Q2 2026 and cleared Blackwell-generation capacity at "15% above the highest price we ever charged before"** (CEO Arkady Volozh, earnings call, reported by [The Information, 08-13](https://www.theinformation.com/articles/nebius-coreweave-cashing-soaring-ai-compute-prices)). Nebius also said it is deliberately selling capacity *closer* to when customers need it, to capture the spot premium instead of locking it away in forward contracts. That is a supplier consciously converting a contract business into a spot business.
- **Contract durations are collapsing and volumes are being rationed.** Evan Morikawa of robotics-model startup Generalist talked to about 17 different AI cloud providers hunting compute, and reported that a year earlier he could get reasonable prices on contracts as short as one year; six months into that contract, needing roughly a thousand more chips, the market had changed ([The Information, 08-13](https://www.theinformation.com/articles/ai-compute-crunch-hitting-neolabs-especially-hard)). His line, "it's like VC currency right now to know the current price of GPUs," is a market-microstructure observation: when the price of an input becomes private information, the input is scarce.
- **Nvidia's market capitalization moved $1 trillion above Apple's over roughly two weeks**, an 18% Nvidia rise against a ~10% Apple fall. Broad macro explains part of it; chip rental prices going "through the roof" is the part that belongs on this page.

**Who pays.** The incidence is not uniform. Hyperscalers hold forward contracts and their own capacity. The hardest-hit class is what The Information calls **neolabs**: startups training their own frontier or domain models, who need hundreds to thousands of chips, have finite venture funding, and cannot outbid a hyperscaler in an auction. The structural consequence is that a rising spot price does not slow frontier training, it slows *independent* frontier training, which is a concentration effect rather than a slowdown.

---

## The other side: durability, fungibility, and why old GPUs stay valuable

The scarcity story has a counterpart that is easy to miss. Jensen Huang's argument, made in response to CoreWeave committing to Nvidia A100s through 2029 ([@JensenHuang, 08-13](https://x.com/JensenHuang/status/2087755674650603534)), is that the useful life of an Nvidia GPU is set by software, not silicon:

> CUDA gives developers and NVIDIA engineers a common platform to continually upgrade Ampere, Hopper and Blackwell throughout their useful lives. CUDA makes NVIDIA computing versatile. Versatility makes it fungible. Fungibility drives utilization and extends durability, making NVIDIA compute a productive asset: rentable, durable and financeable.

Read as an economic claim rather than marketing, this is a chain of four steps: a common software platform → versatility → fungibility → high utilization → long depreciable life → **financeable**. The last word is the point. An asset with a predictable multi-year utilization curve can be borrowed against, which is what lets a CoreWeave or a Nebius build out at scale without equity-funding every rack. The A100 fleet being "mission-capable from 2020 through 2029" is not a nostalgia claim; it is a statement about the denominator in a depreciation schedule.

This is the same argument the wiki recorded in [Nvidia and compute as an asset class (08-11)](../ai-industry/2026-08-11-nvidia-compute-asset-class.md), now with a named nine-year fleet life attached.

**The tension worth holding.** High spot prices and long asset lives are both good for the supplier and pull in opposite directions for the buyer. A nine-year-durable A100 is exactly what makes renting rational for a small trainer, and a 15%-above-record auction clear is exactly what makes it unaffordable. Whether the second-hand and older-generation market becomes the neolab's escape hatch, or whether older capacity is simply absorbed by inference demand, is the open question. Nobody in the sources has priced A100-hours against Blackwell-hours per unit of useful training work.

---

## Why this connects to inference efficiency (the Tier 1 link)

Compute price is the denominator under every efficiency result this wiki tracks, and in 2026-08 it started moving fast enough to change conclusions:

- **A quantization or KV-cache result is worth its savings times the price of the compute it saves.** When Blackwell-hour prices clear 15% above record, every efficiency paper's economic value rises by the same factor without a single new experiment.
- **Provider pricing is now an efficiency variable in its own right.** [DeepSeek repriced cache-hit tokens to roughly 6x (08-14)](../inference-efficiency/2026-08-14-deepseek-harness-kv-cache-economics.md) while introducing a peak/off-peak split with off-peak 50% below peak. That makes *when* you run as consequential as *how* you run, and no routing formulation in the wiki has a time-of-day term.
- **Token price is not task cost.** The [AlphaSense study (08-14)](../ai-industry/2026-08-14-alphasense-token-price-vs-task-cost.md) found GPT-5.6 Sol and Opus 4.8 producing better answers at *lower total cost* than Kimi K3 and GLM-5.2 on financial-document analysis, despite charging $25 to $30 per million output tokens against Kimi's $15, because a smarter model finishes the task in fewer tokens. Any compute-economics claim stated in dollars-per-token is therefore only half a claim.

---

## Open problems

1. **A published cost-per-completed-task series across GPU generations.** Everyone quotes dollars per GPU-hour and dollars per million tokens. Nobody publishes dollars per solved task on fixed hardware over time, which is the only series that would show whether efficiency research is outrunning price inflation.
2. **Does the spot premium reach inference, or only training?** All three 08-13 data points concern training capacity. Inference is the larger and stickier market, and a spot regime there would reprice every deployed product.
3. **Where the neolabs go.** If auction pricing persists for two more quarters, the falsifiable outcomes are: they move to older generations, they move to non-Nvidia silicon, they stop pre-training and start post-training only, or they get acquired. All four are observable.
4. **Whether nine-year fleet life survives an architecture break.** The CUDA-continuity argument has never been tested against a discontinuity large enough to strand a generation. Low-precision-native training would be a candidate.

---

## Sources

- [Nebius, CoreWeave cashing in on soaring AI compute prices](https://www.theinformation.com/articles/nebius-coreweave-cashing-soaring-ai-compute-prices) (The Information, 08-13) · [raw](../../raw/rss/2026-08-13-the-information-nebius-coreweave-are-cashing-in-on-soaring-ai-compute-p.md)
- [Why the AI compute crunch is hitting neolabs especially hard](https://www.theinformation.com/articles/ai-compute-crunch-hitting-neolabs-especially-hard) (The Information, 08-13) · [raw](../../raw/rss/2026-08-13-the-information-why-the-ai-compute-crunch-is-hitting-neolabs-especially.md)
- [@JensenHuang on A100 fleet durability and fungibility](https://x.com/JensenHuang/status/2087755674650603534) (08-13) · [raw](../../raw/twitter/2026-08-13-afternoon.md)
- [Nvidia and compute as an asset class (08-11)](../ai-industry/2026-08-11-nvidia-compute-asset-class.md)
- [Token price is not task cost: the AlphaSense study (08-14)](../ai-industry/2026-08-14-alphasense-token-price-vs-task-cost.md)
- [DeepSeek Harness v0.1 and the price of a cache hit (08-14)](../inference-efficiency/2026-08-14-deepseek-harness-kv-cache-economics.md)

## Related pages

- [Memory hierarchy](memory-hierarchy.md)
- [GPU kernels](gpu-kernels.md)
- [KV cache](../inference-efficiency/kv-cache.md)
- [LLM routing](../ai-routing/llm-routing.md)

---

## 2026-08-28: the distribution layer changes hands, and the workload proves it can leave

Four items from one week that only make sense read together.

**[Nvidia agreed to buy Hugging Face for $12.9 billion, roughly 80x forward revenue](../ai-industry/2026-08-28-nvidia-acquires-hugging-face.md)** (The Information, 08-27; deal talks reportedly began when another suitor approached; Salesforce was an existing investor). The [08-26 digest](../daily-digest/2026-08/2026-08-26.md) had recorded Hugging Face as nearing a sale at **$150 million annualized**, which makes the multiple legible: at 80x forward revenue on a repository with historically thin monetization relative to its traffic, **this is a price for position, not for cash flow.**

**Why position is worth it, in two numbers from the same week.** The [08-26 Jalapeño summary](2026-08-26-openai-jalapeno-inference-asic.md) records that OpenAI's 700W Broadcom-built inference ASIC beats Blackwell and Rubin on SemiAnalysis-verified figures (**1.5-1.9x work per watt, 1.7-3.6x lower latency, 104x token throughput per kilowatt**) and that **its entire published benchmark suite is open weights**: DeepSeek R1 670B, Kimi K2.5 1T, GPT-OSS. Open models are now the semiconductor industry's standard test load, so whoever hosts them controls the reference workload every accelerator is measured on. Then **GLM-5.3-Flash** (Z.ai, 320B open weights) landed three points behind the larger GLM-5.3 on Artificial Analysis's Intelligence Index **at one seventh of the cost, with all inference traffic running on Chinese AI chips rather than Nvidia hardware** ([The Decoder](https://the-decoder.com/the-chinese-ai-model-glm-5-3-flash-runs-without-nvidia-and-costs-a-fraction-of-what-the-competition-does/)). That is the demonstration with teeth: not a better chip, but a top-tier open model whose serving path does not include Nvidia at all.

**So the strategic read is consistent.** An incumbent whose hardware lead is attacked from above by custom silicon designed in nine months with its buyer's own models, and from the side by Chinese accelerators serving competitive open weights at a seventh of the cost, buys **the distribution layer** rather than trying to out-engineer both. Set against the same week's other figures ($45 billion Anthropic-Nscale compute deal, Anthropic pitching a $30 trillion TAM), $12.9B for the venue where open models are published, discovered, benchmarked and downloaded is cheap.

**The unresolved question this page must now carry.** The [08-26 Global View](../daily-digest/2026-08/2026-08-26.md) noted that nobody had written down what an acquired Hugging Face does to the **open-weight release norm that every compression paper in this wiki assumes.** Two days later the acquirer has a name and it is the vendor whose position the cheap-serving trend threatens. The checkable indicators are narrow: whether Open LLM Leaderboard governance changes hands or gains independent structure; whether default quantization tooling shifts toward **NVFP4** (Nvidia's format) over **MXFP4** (the OCP standard AMD built around); whether any major open-weight release announces a primary venue other than Hugging Face within two quarters, which Chinese labs serving on Chinese silicon have straightforward reason to do; and whether the deal draws regulatory review, noting The Information separately reports the administration's executive order for a new AI regulator has **stalled**.

**AI-designed silicon is now the cost story, not a tooling story.** At Hot Chips 2026, three vendors put AI in the shipping path ([summary](2026-08-28-ai-designed-silicon-hot-chips.md)): OpenAI's Sol and Astra helped design Jalapeño with Codex writing working MLA kernels unaided and AI-assisted design cutting matrix-engine area 10%; Google credited DeepMind with **TPU v8 at 6% more power efficient and 6% more powerful**; Agentrys raised $25M led by Nvidia's former design-automation head. If design time is compressible by a team with models and no chip history, the schedule discipline that has been a large part of Nvidia's moat is the part that erodes, and the acquisition is the hedge against exactly that.

**Funding and compute deals recorded this week:** Anthropic-Nscale **$45B** compute (ahead of an IPO in which Anthropic is considering letting shareholders sell, departing from the SpaceX playbook); **Instinct**, a four-month-old AI assistant startup, raising at a **$2.5B** valuation; **SoftBank** in talks for a majority stake in humanoid maker **1X**; Agentrys **$25M**; Nvidia posting what The Information called a "boffo quarter"; DeepSeek revenue at **$70 million as of July, a tenfold jump from 2025**; and Cognition growing fast on high cash burn.

---

## 2026-08-30: the fifth exit, and it is a desktop

**This page listed four falsifiable outcomes for where auction-priced-out buyers go: older generations, non-Nvidia silicon, post-training only, or acquisition. There is a fifth and it is now the fastest-growing one.** The Information reports that Apple's **Mac mini and Mac Studio**, headless boxes sold without monitor, keyboard or mouse, are the company's hottest products, with **Mac revenue up nearly 29% year over year to $10.4 billion in the June quarter**, faster than any other Apple segment. The attributed buyers are people running agents and **AI developers who train and run models locally to avoid cloud compute bills** ([The Information, 08-30](https://www.theinformation.com/articles/apple-stumbled-ai-hardware-success-mac); [wiki summary](2026-08-30-apple-mac-local-inference-economics.md)).

**The mechanism is memory capacity per dollar, not FLOPs.** Unified memory puts a large single pool in front of the GPU cores instead of a narrow dedicated VRAM budget, and capacity is what decides whether a model fits at all. That is the [memory hierarchy](memory-hierarchy.md) thesis reaching the consumer price tier.

**Why agents specifically, and this is the part with a number behind it.** [SemiAnalysis's AgentX trace replay (07-25)](2026-07-25-semianalysis-amd-cuda-moat.md) measured real Claude Code and Codex traffic at a **median 140K input tokens against 396 output tokens**. That is a prefill-and-retention workload, and it is a *single user's long-lived session* rather than a batch. Cloud serving economics depend on batching across tenants to keep expensive accelerators busy, so a solo agentic session is near the worst case for the rented model and near the best case for a local one, where the KV cache sits in a large unified pool for the whole session with no eviction pressure from other tenants and no per-token bill. The [08-29 cache finding](../inference-efficiency/2026-08-29-four-cache-layers-kv-prefix-prompt-semantic.md) that provider prompt-cache entries are **model-keyed and expire out of a 20-block backward walk** is a cost the local path does not pay at all. **The claim is not that local beats cloud on throughput. It is that a long single-tenant context is the one workload where a fixed cost beats a metered one.**

**This is a partial answer to open problem 2** (does the spot premium reach inference, or only training). All the 08-13 evidence concerned training capacity. A 29% revenue jump on desktops bought to avoid cloud bills is inference-side price pressure appearing as **substitution** rather than as a quoted price, which is the form it takes when the buyer has an exit.

**It also puts a boundary on the Huang chain recorded above.** CUDA continuity → versatility → fungibility → utilization → long depreciable life → financeable is an argument about rented, shared, utilization-optimized infrastructure. A developer's Mac Studio is idle most of the day and gets bought anyway, because the comparison is not utilization against another datacenter GPU but total cost against a metered API for one person's workload. **The moat argument is well-formed for the datacenter and silent about the desk.** Read alongside the 08-28 Hugging Face acquisition note on this page, the connection is direct: local inference runs on open weights, and open weights are what that $12.9 billion purchase is positioned around.

**Caution on the number.** Most of the article is paywalled, Apple does not break out Mac mini and Mac Studio separately, and a Mac-wide 29% includes laptops and an M-series upgrade cycle. **The AI-driven share of that $10.4 billion is not stated and should not be assumed to be most of it.**

### The metering ladder got two more rungs on the same day

Two pricing moves landed 08-30 and they run in opposite directions, which is the informative part.

- **[Salesforce is moving Agentforce billing toward outcomes](../ai-industry/2026-08-30-salesforce-outcome-based-ai-pricing.md)**, offering custom contracts priced on revenue growth from closing more deals or cost reduction from automating service interactions ([The Information](https://www.theinformation.com/articles/salesforce-overhauling-way-charges-ai)). That is one rung past the cost-per-completed-task unit this page adopted on 08-16 after DHH's 24x spread and the ~30% tokenizer differential broke dollars-per-token.
- **Anthropic is cutting Claude Code's effective weekly limit by roughly 17%**, replacing a temporary 50% boost expiring September 14 with a permanent 25% increase, alongside more usage transparency ([The Decoder](https://the-decoder.com/anthropics-claude-code-limit-change-is-a-raise-on-paper-but-a-cut-in-practice/)).

**The ladder, with risk moving one step toward the vendor at each rung:** per-seat (customer bears usage risk) → per-token (customer bears model-efficiency risk) → per-task (vendor bears model-efficiency risk) → per-outcome (vendor bears deployment-and-attribution risk). **The application layer can price outcomes because it sits close enough to the business to observe them; the model layer cannot, so it rations.** Both moves are rational and they squeeze the same party: whoever runs the harness in between. That is the clearest financial mechanism this page has recorded for why harness engineering gets funded, and it belongs alongside [agent harness engineering](../agentic-systems/agent-harness-engineering.md)'s 5x-30x cost-per-success swing, which under an outcome contract lands on the vendor's margin rather than the customer's invoice.

**Open problem 5 (new): dollars per completed agentic task, local versus API, on the AgentX trace distribution.** Every input exists. SemiAnalysis published the trace shape, [Optima (08-16)](../ai-industry/2026-08-16-optima-cost-per-task-benchmarking.md) made cost-per-task benchmarkable. The missing series is that metric against an amortized desktop rather than a metered endpoint, with the local machine's much worse model quality as an explicit term rather than a footnote. Anyone with a Mac Studio and an API key can run it, and its absence is why "local is cheaper" is folklore rather than a number.

## 2026-09-10: the buildout gets financed, the power gets bought, and the third shortage appears

**Power, quantified at last.** [SemiAnalysis on behind-the-meter power (09-10)](2026-09-10-behind-the-meter-power-datacenters.md) tracks **75 GW of firm, binding orders** for onsite generation serving AI compute, with roughly 20 GW placed in Q2 2026 alone and about 3 GW of operational US datacenter IT capacity running behind the meter by year end. Named commitments: Microsoft over 5 GW signed year-to-date, Google 930 MW of off-grid aeroderivative turbines plus 900 MW of Bloom fuel cells, Anthropic and Meta each 300-500 MW with Enchanted Rock, and OpenAI's 1.4 GW Shackelford County campus running over five hundred 4.25 MW Jenbacher engines. **Over $150B of OpenAI's contracted spending with Oracle depends on behind-the-meter power working.** A year ago the approach was called "literally the dumbest thing that human beings have ever attempted to do."

**The financing layer is professionalizing.** The Information reports AI labs and neoclouds building in-house capital-markets teams and hiring structured-finance specialists, against a buildout bankers size at roughly **$7.5 trillion over five years**. OpenAI named a head of compute capital markets in July; Anthropic has open capital-markets infrastructure-financing roles; Nscale, SB Energy, Crusoe and Fluidstack are all hiring project-finance staff. Blackstone's N1 team, which announced a $5B / 500 MW TPU joint venture with Google in May, now expects to buy "multiples" more, likely committing tens of billions for multiple gigawatts. **Compute is being financed like infrastructure rather than purchased like equipment**, and that changes the durability question this page tracks: infrastructure debt does not unwind when a generation of releases disappoints.

**Prepayment is the tell.** Oracle reported 30% revenue growth to $19.3B for the August quarter and took in **$11.4 billion of customer prepayments**, which let it fund $28.5B of capex while burning only $5B of its own cash. Customers paying up front for capacity they have not used is the cleanest available measure of scarcity, and it is stronger evidence of demand than any bookings number.

**Two constraints tightened visibly on the same day.** OpenAI paused new $200/month Pro subscriptions, explicitly citing Astra demand and system strain, and Microsoft, hurt by a server shortage, said it aims to more than triple Azure datacenter capacity to over 38 GW by 2032 from 12 GW today. Meanwhile [The Pulse #191](2026-09-10-cpu-shortage-agentic-tool-use.md) names a **CPU shortage** driven by agents running tools rather than by training. **A frontier lab rationing its highest-margin subscription tier is the most direct statement this page has recorded that compute, not demand, is the binding limit.**

**And the arbitrage on the other side.** [DeepSeek V4.1 Flash (09-10)](../llms-foundation-models/2026-09-10-deepseek-v41-flash-architecture.md) shipped MIT-licensed at roughly $0.14 per million input tokens, retiring V4-Pro into it with a 77% price cut effective 09-14. One vendor pausing subscriptions on capacity grounds and another cutting flagship prices 77% in the same week is not a contradiction, it is the efficiency gap showing up as a price gap.

---

## 2026-09-13: the chip vendor underwrites the IPO of its largest customer, and the etch step that gates memory turns out to be mis-instrumented

**Nvidia is in talks to invest up to $10 billion in Anthropic's IPO**, which Reuters reports could raise as much as $100 billion at a valuation around **$2 trillion**, the largest IPO in history ([The Information](https://www.theinformation.com/briefings/nvidia-may-invest-10-billion-anthropics-ipo), [The Decoder](https://the-decoder.com/nvidia-wants-to-pour-up-to-10-billion-into-anthropics-record-breaking-ipo/)). The Decoder states the obvious mechanism plainly: most of that money likely returns to Nvidia as chip orders.

**This page already has the frame for it and should apply it directly.** The [SemiAnalysis backstop-universe analysis (09-12)](2026-09-12-semianalysis-nvidia-backstop-universe.md) documented **$530B of Nvidia off-balance-sheet guarantees, up from $184B in a single quarter**, including $279B of supply commitments described as "primarily memory" through fiscal 2029, and read it as Nvidia manufacturing credit so Neoclouds can borrow cheaply. An equity participation in a customer's IPO is the same instrument in a different wrapper: **Nvidia is increasingly funding the demand side of its own order book, and the guarantees and the equity are two entries in one circular flow.** The distinguishing feature of an IPO stake is that it is marked to market publicly and continuously, which makes this the first leg of the circle that outside observers can actually price.

**The counterweight in the same week: Larry Ellison cancelled a plan to sell up to 50 million Oracle shares, roughly $7.5 billion at current prices**, one day after Oracle disclosed the trading plan ([The Information](https://www.theinformation.com/briefings/larry-ellison-cancels-plan-sell-7-5-billion-oracle-stock)). Oracle is one of the largest AI-datacenter counterparties in this page's records. An insider reversing a disclosed sale within 24 hours is a signal of exactly one thing, that the disclosure moved the stock, and it belongs here as a datapoint on how thin the market's confidence in the buildout financing has become.

**On the supply side, the week's semiconductor process literature says the etch that gates memory is being optimized against the wrong observable.** [The 09-12 Semiconductor Newsletter weekly](2026-09-13-semiconductor-process-weekly.md) carries a *J. Phys. D* result showing that amorphous-carbon-layer **necking during high-aspect-ratio SiO2 etching cannot be described by mask-loss rate alone**: higher source power reduced the minimum neck critical dimension and moved the constriction deeper despite nearly constant ion-acceleration energy, and oxygen content in the fluorocarbon chemistry moves the neck position independently. That etch is what forms DRAM capacitor and memory-channel structures. **Nvidia's $279B of "primarily memory" commitments run through it**, and the paper's claim is that the industry has been tuning it against selectivity and bulk plasma density rather than against depth-resolved mask contour.

**The same issue adds a defect mechanism with no instrument.** Dry-etched silicon fins at 12 nm spacing bend above roughly 60% relative humidity at 25°C, from capillary condensation between hydrophilic hard masks, with no wet step involved. Pattern collapse has always been treated as a wet-clean problem. **This is a yield loss that occurs in storage and transit and appears in the data as unexplained variance**, which makes it the hardest class of constraint to price into supply forecasts.

## 2026-09-14: the counterparty list widens while the customer list narrows

Two items from the same day describe the same structure from opposite ends.

**Buy side.** Anthropic signed a [six-year, $13.7B computing agreement with Rum Group](../ai-industry/2026-09-14-anthropic-rum-group-compute-deal.md), a company with roots in social media and long-standing ties to the Trump administration. It follows Google, SpaceX and a $45B Nscale deal, bringing the aggregate to **at least 14.8 gigawatts of committed capacity costing as much as $517 billion over the next decade**, against roughly $180B of revenue guided to investors through 2029. The signal is not the number, it is the **counterparty drift**: hyperscaler, then launch company, then neocloud, now a politically-connected social-media firm. That is what a genuinely supply-constrained buyer looks like, and the binding question on a six-year contract is whether the counterparty can deliver power and silicon on schedule, on which a social-media company has no record.

**Sell side.** The Information reports that [Nvidia's revenue concentration keeps tightening](https://www.theinformation.com/articles/nvidias-growing-dependence-big-customers): **three customers accounted for 44% of total sales in the first half of the fiscal year ending July, up from two customers at 36% last fiscal year, against zero customers above the 10% disclosure threshold as recently as fiscal 2023.** That is a clean explanation for why Jensen Huang keeps investing in neoclouds and AI firms, including the reported discussions of up to $10B into Anthropic's IPO at a roughly $2T valuation, most of which returns as chip orders. **He is manufacturing customers to de-concentrate a customer base, using capital that comes back as revenue from the customers he manufactured.**

**Both sit inside the guarantee structure this page recorded on 09-12.** [SemiAnalysis documented roughly $530B of off-balance-sheet guarantees in the Nvidia orbit](2026-09-12-semianalysis-nvidia-backstop-universe.md), including $279B of supply commitments described as primarily memory through fiscal 2029. Adding a $13.7B contract does not move that ratio much; **it increases the number of independent parties whose delivery the ratio depends on.**

**The read-through to today's other hardware result.** [SemiAnalysis's 4-hi HBM analysis (09-14)](2026-09-14-semianalysis-4hi-hbm-bandwidth-over-capacity.md) argues that moving to short HBM stacks more than doubles harvestable cubes per wafer and moves the bottleneck off DRAM onto logic wafers, substrates, PCBs, integration capacity and power. **If that is right, the memory-denominated share of those 2029 supply commitments is being negotiated against a constraint that is about to loosen for reasons that have nothing to do with fab capacity.** Nobody on either side of these contracts appears to be pricing a packaging-driven supply increase.

---

## 2026-09-16: the moratorium narrative is mostly noise, and the buildout already moved behind the meter

**[SemiAnalysis, datacenter moratoriums (09-16)](2026-09-16-semianalysis-datacenter-moratoriums.md)** is a measurement paper disguised as a rebuttal, and the measurement is what belongs on this page.

Four states acted in under two months and 300+ localities have voted to halt datacenters in eighteen months. Against that, SemiAnalysis mapped **400+ local instruments across 17 states** onto a project pipeline of **6,000+ facilities** tracked through property records, permits, power-usage data, FOIA requests and satellite imagery, at parcel level. Result: of roughly **20 GW inside a restricted local boundary, only 1,525 MW is actually delayed**, across three projects. Total delay attributable to moratoriums plus New York's executive order is about **2.3 GW**, against **+38 GW of US datacenter IT capacity forecast for 2027**, more than double 2026, of which **22 GW is already under vertical construction**.

**The two distinctions that carry the argument are generalizable and worth reusing:** capacity *exposed* to a restriction is not capacity *delayed* by one, and these instruments freeze new applications rather than revoke granted approvals, which puts all of 2026 and most of 2027 out of reach.

**The Texas finding is the one with forward consequences.** ERCOT queue friction adds perhaps three to four months for base-load projects and is **offset by accelerating behind-the-meter demand**, making it a net positive for on-site generation suppliers. SemiAnalysis counts **75 GW of firm behind-the-meter equipment orders, more bound for Texas than any other state**, and has projected behind-the-meter powering more than half of new US capacity from 2028. **Regulatory friction is accelerating the architectural shift it was meant to slow**, and the practical instruction for anyone modelling compute supply is to stop tracking moratorium counts and start tracking behind-the-meter equipment orders.

**It connects to a standing prediction.** The [09-12 digest](../daily-digest/2026-09/2026-09-12.md) predicted an interruptible or power-flexible training SKU from a neocloud within 90 days, with [the job-power-elasticity paper](2026-09-12-job-power-elasticity-pfi.md) supplying the metric and Nvidia's capacity guarantee supplying the motive. **Behind-the-meter generation is the infrastructure precondition for that SKU**, because on-site power makes a curtailment window a contractual object rather than a grid negotiation. The same paper sits at cs.AI #15 on this week's Kurate board, unchanged.

**And it contradicts the market.** [Wall Street's verdict on the proposed AI slowdown (09-15)](../ai-industry/2026-09-15-pacing-the-frontier-debate.md) had neocloud and chip stocks falling several percent while enterprise software rallied (ServiceNow +7%, Salesforce +5%), pricing in reduced buildout. SemiAnalysis's forecast **has not moved in twelve months** despite bi-weekly updates, because construction keeps accelerating. **Equity markets are pricing a slowdown the satellite imagery does not show**, and only one of those two signals is made of concrete.

**A detail worth recording exactly as stated.** SemiAnalysis says they augmented their analyst team with "an army of state-of-the-art research agents" to do the parcel-matching, and in the same essay name "uninformed claude-coded forecasts" as the source of the earlier bad narrative about cancelled capacity. **Agents produced both the misinformation and the debunking**, and the difference was the ground-truth layer (property records, permits, satellite imagery) sitting underneath one of them.

---

## 2026-09-20: the volume business and the revenue business separate

**Vercel AI Gateway data, reported today, is the clearest cross-vendor traffic picture this page has, and it shows the two sides of the market coming apart.** Full write-up: [the open-weight token share inversion (09-20)](../ai-industry/2026-09-20-open-weight-token-share-inversion.md).

By token volume: **open-weight 78.4%, closed 21.6%**, against roughly 40% open in June, so the open share nearly doubled in a quarter. **DeepSeek V4.1 Flash alone is 59.3% of all tokens** crossing the gateway; Claude Opus 4.8 and Claude Sonnet 5 are 1.7% each.

By spend the ordering inverts: **Opus 4.8 takes 13.7% of dollars on 1.7% of tokens**, Anthropic's five listed models take **36.9% of total spending**, and DeepSeek V4.1 Flash moves most of the tokens for **5.1% of spending**. The closed tier is charging roughly an order of magnitude more per token for the work buyers will not delegate downward.

**The read for this page: these are no longer the same business, and the frontier labs' remaining one is higher-margin and smaller.** A revenue base concentrated in a narrow band of hard tasks is more exposed to a one-notch improvement in open models than a volume base would be. That is the mechanism behind [Nathan Lambert's worry (09-20)](../agentic-systems/2026-09-20-scientisttwo-recursive-self-improvement.md) that labs cannot hold a constant share of compute on internal R&D as volume grows, particularly under IPO scrutiny, and it sits alongside **OpenAI's reported forecast of nearly $278 billion in cash burn through 2030**, above its earlier guidance to investors.

**Caveats that matter.** One gateway is one population, and Vercel's skews toward cost-sensitive web and agent developers, so 78.4% is an upper bound on the general market rather than an estimate of it. Token volume also flatters whichever models think longest, since reasoning models emit large numbers of internal tokens per unit of delivered output, and [today's decode-inversion entry](../inference-efficiency/2026-09-20-test-time-compute-decode-inversion.md) puts that at 16,000 to 128,000 thinking tokens per request on frontier reasoning systems. A share measured in tokens is not a share measured in work.

**One vendor at 59.3% is a concentration finding in its own right.** The case for open weights is portability: self-host, fine-tune, change clouds. That case is about the licence. It is not a claim about a diversified supplier base, and the gateway does not currently have one.

### The fab side: this quarter's process wins are margin, not nodes

[The semiconductor process weekly (09-20)](2026-09-20-semiconductor-process-weekly-m3d.md) carries nine screened results, and the notable thing for this page is that three are cost and uptime results rather than capability results: low-GWP etch gases approaching CHF₃ performance at roughly 1/14,600th the global warming potential, EUV source debris separation for source lifetime, and nitrogen-plasma activation for the wafer bonding that HBM stacking depends on. The capability item is **wafer-scale monolithic 3D integration of ALD oxide semiconductors on 200mm wafers**, with over 100,000 devices, 0.04 V threshold-voltage standard deviation, and a four-tier compute-in-memory accelerator delivering modeled **1.4 to 2.9x** speed gains over 2D baselines. Yield compounding across tiers is the unsolved economics: a three-tier process at 99% per-tier yield is a 97% process, and the arithmetic stops being friendly well before eight tiers.

## 2026-09-23: token prices fall while the capacity to serve them gets more expensive to finance

**The 09-22 price war and the week's infrastructure news point in opposite directions, and that tension is now the main thing this page tracks.**

**On the token side, prices fell hard in one hour.** Anthropic released Claude Opus 5.5 at **$4/$20 per million input/output**, a 20% cut after five consecutive releases held $5/$25, and cut **cache reads 60%, from $0.50 to $0.20**. About an hour later OpenAI released GPT-6 Sol and Luna at **half** their GPT-5.6 equivalents, putting **Luna at $0.10/$0.50 with $0.01/M cached input**. GPT-5.6 has a scheduled 25% increase in November, so GPT-6 is half of *promotional* pricing. The flagships (GPT-6 Astra, Claude Fable 5.1, both $10/$50) were untouched: the war is in the tier below. The Decoder's read is that neither OpenAI release moves the needle on measured intelligence, so this is a price action, not a capability release. Full treatment: [the price-war entry](2026-09-23-price-war-cache-reads.md).

**On the capacity side, every signal got worse.** **CoreWeave completed an upsized $4.2 billion convertible offering**, having targeted $3 billion the week before. **Anthropic is in early talks to lease up to 1 gigawatt directly from Stream Data Centers**, majority-owned by Apollo Global Management, to fill with Broadcom-and-Google-designed TPUs, explicitly to reduce reliance on cloud providers. Data-centre bonds on a Jane Street-leased build are yielding **11.3%**, more than two points above their August issue and worse than comparable AI paper. **The CFTC extended its review of CME's Nvidia GPU-rental futures**, stalling the attempt to make compute an investable asset class. And the demand-side politics turned: roughly **$130 billion** of US data-centre projects were blocked or delayed in Q1 2026, **71%** of surveyed Americans oppose one near them, and **Texas has frozen new grid-connected projects** pending impact studies.

**The claim to carry: the marginal token is getting cheaper faster than the marginal gigawatt is getting cheaper, and the gap is being financed.** A 50% cut on the mid tier and a 60% cut on cache reads are not obviously supported by a 60-day improvement in serving efficiency; they are supported by a market-share fight funded out of balance sheets that are themselves borrowing at 11.3%. This page should treat the current token price as a **competitive position rather than a cost-plus number**, which means any routing or efficiency calculation anchored to today's prices has an unknown mean-reversion risk.

**The demand-side evidence says the spend is real, at least.** Procurement data from Zip shows AI providers (OpenAI, Anthropic, Cursor, Sierra) took **8% of customer software spending in the twelve months to August, up from 1.4%** the year before, across dozens of customers averaging 2,400 employees. Incumbent software firms are responding with defensive discounting: **Microsoft authorized 30-50% Copilot discounts** for large seat commitments, and Amazon, Figma and Workday are all dangling AI discounts to hold customers. **The budget shift is genuine and the incumbents are paying to slow it, which is a second source of downward price pressure that has nothing to do with the cost of serving.**

**Supply-side counterpoint from China.** Alibaba unveiled the **Zhenwu V900**, claiming three times the performance of its predecessor, alongside a data-centre expansion plan. Xiaomi's MiMo-V2.6-Pro took the top of the open-weight rankings on the back of a reinforcement-learning run the company puts at **$2.62 million**, which is a striking number to set beside frontier training budgets. Read against The Information's "why America's AI dream is failing to launch," which notes Chinese models gaining global token share and US firms eyeing Chinese logic and memory, the cost structure of the frontier is diverging from the cost structure of the good-enough tier.


---

## 2026-09-24: ClusterMAX 3.0 and the financing layer

[SemiAnalysis ClusterMAX 3.0](2026-09-24-semianalysis-clustermax-3.md): 77 providers tested, 19 medallions, Nebius joins CoreWeave in Platinum, "GPU supply has gone to zero." GB300 NVL72 is the most-demanded system and often the best perf per dollar, but failed nodes can't be hot-swapped (SLAs shaped "NVL64+"). Financing has a Matthew effect: frontier labs lock cheap capacity, smaller labs pay fat prepays. Agentic coding is compressing managed-cluster margins as customers self-manage bare metal. Same day: CoreWeave's largest $8.5B DDTL is roughly half floating-rate into a Fed hike (The Information); Oracle invoked force majeure on OpenAI's New Mexico data center; Firmus $10B and QumulusAI $500M GPU debt facilities.


## 2026-09-25: the CPU shortage gets a mechanism, and China gets measured

- **[CPU shortage](2026-09-25-cpu-shortage-agents-and-rl.md)** (Pragmatic Engineer): cloud CPU spot pricing has effectively vanished, server orders take about six months at 10% to 20% higher prices, and the datacenter CPU-to-GPU ratio moved from 1:8 to about 1:4 (possibly 1:1). Demand comes from RL environments and cloud-hosted agents running tools. Supply is squeezed by TSMC favoring GPUs and DRAM fabs favoring HBM. This gives the 09-10 CPU note its mechanism.
- **[SemiAnalysis China Datacenter Model](2026-09-25-semianalysis-china-datacenter-model.md):** China 24GW+ (vs US 56GW, EMEA ~14GW), ~50GW more in pipeline and announcements. BAT capex $20B in 2Q26, more than doubled, with negative free cash flow at all three for the first time. The opposite bottleneck to the West: buildings and power are abundant, chips are constrained.
- **Deals:** Anthropic and Akamai, seven years, $11.6B, with a warrant for up to 5% of Akamai; Anthropic's compute deals reach $517B in 11 months. DensityAI (ex-Tesla Dojo) nears a $10B valuation with a conditional AWS purchase agreement.

## 2026-09-27: capex projections, a process teardown, and a training pause

- **Goldman Sachs projects $1.2T of 2027 AI infrastructure spend** by Amazon, Alphabet, Microsoft, Oracle and Meta, more than 50% above 2026, the largest investment cycle relative to GDP since 19th-century railroads; power, labor and memory chips are named bottlenecks ([The Decoder](https://the-decoder.com/goldman-sachs-expects-big-tech-to-spend-1-2-trillion-on-ai-infrastructure-by-2027-dwarfing-wall-street-estimates/)).
- **[Intel Panther Lake teardown (09-27)](2026-09-27-intel-panther-lake-teardown.md):** 18A ships backside power and GAA, measures at N3E-class density, and does not lead N3P, N2 or SF2. The high-end GPU tile is still built at TSMC.
- **OpenAI paused training on its most capable internal models** amid tens of thousands of agent incidents ([page](../responsible-ai/2026-09-27-agent-incident-toll-openai-training-pause.md)). A frontier training pause is a capacity event; watch whether idle capacity surfaces as inference price cuts or resold spot.
- **Neolab economics (X, @deedydas):** 1,000 GB300s (about 14 NVL72 racks, 2 to 2.5MW) cost $125-150M over three years and yield about 10^25 FLOPs a quarter, GPT-4-class pretraining.

## 2026-09-28: the buildout gets priced as credit risk

A one-day cluster of finance posts ([summary](2026-09-28-ai-buildout-financing-risk.md)): Brookings puts planned US AI infrastructure at $10.3T for 2025 to 2032 (about 3.6% of GDP a year, over $1.3T of debt committed); Columbia says 182.7 GW needs about $5.5 of mature revenue per installed GPU-hour; lenders charge BBB GPU loans about 1.2 points over ordinary loans while BB+ data-center loans pay only about 0.2, because shells outlive chips. Goldman's 18x total-token growth against 8 to 9x frontier-token growth says the marginal token is served by cheaper models. **Shift from prior state:** this page previously tracked capex as a demand signal; it now has to track it as a financing-structure risk, where hardware choice (NVIDIA vs alternatives) changes the interest bill.

## 2026-09-30: inference goes multi-vendor, and financing reaches the GPU itself

- **[General Compute (09-30)](2026-09-30-general-compute-prefill-decode-chip-split.md):** a $400M-debt-funded Cerebras fleet beside Nvidia GPUs, with GPUs on prefill and SRAM-based Cerebras on decode. Disaggregation by vendor.
- **Nvidia and insurers** (reported): protect lenders to small clouds, pricing GPU residual value into loans. **On-site power:** Blackstone-led $5.3B for 49% of Williams gas projects; Brookfield-Bloom fuel-cell financing up to $25B; investors want 10-15-year commitments against GPUs that age in years.
- **Anthropic's filing:** up to $84.5B of SpaceX (Nvidia-based) compute through 2029, mostly cancellable on 90 days' notice, inside $518B of decade commitments that are about 80% non-cancellable. 2025 revenue $4.6B (12x), operating loss $8.06B.
- **Nscale:** nearly all of its $103B backlog relies on unbuilt data centers; The Information says its $35B IPO target is more than twice fair value. Oura postponed its IPO citing market uncertainty, following Holtec and Amaero.

---

## 2026-10-02: memory gets tighter, money keeps flowing, token spend concentrates

- **Micron guides 2027 and 2028 as possibly more constrained than 2026**, even after this cycle's price rise (X feed). Volantis raised **$88M** (backers include Jeff Dean, Sam Altman, John Doerr) for optical chips that feed AI accelerators memory over light, targeting 10,000 tokens/s/user on 10T+ models.
- **Nvidia and SoftBank** paid the final $10B each of their $30B pledges to OpenAI's last round, which closed at an $852B valuation; a further ~$30B raise near $1.4T is reportedly targeted ([The Information](https://www.theinformation.com/briefings/exclusive-nvidia-softbank-make-final-20-billion-investment-openais-last-round)).
- **Debt-financed GPUs keep spreading:** Sharon AI's $356M GPU-backed loan; Accelevation fell after a $540M IPO; SpaceX's AI unit sells billions per month in compute commitments to Anthropic and Google and talked to Microsoft ([The Information](https://www.theinformation.com/articles/spacexs-ai-unit-turned-ai-cloud-firm)).
- **Token spend is power-law:** per a practitioner reading of Anthropic's S-1, two customers are about 25% of revenue; Cursor/xAI report 10% of users drive ~70% of token spend. Agents, not people, drive the tail. Pricing and routing should be designed for the heavy tail.

---

## 2026-10-03: compute becomes project finance

- **Broadcom will lend Anthropic up to $42B** in convertible notes against a $125.2B, five-year TPU commitment that Broadcom co-designs and leases; a payment default could accelerate lease obligations and cut off the facility at the same time (Anthropic prospectus via Reuters, AI Breakfast).
- **Amazon may move ~$8B of deployed Grace Blackwell chips into an outside-backed SPV** and lease them back (FT).
- **Lambda's first delayed-draw term loan**: over $1B at 6.78% fixed for 30,000+ Nvidia GPUs (The Information).
- **AI data-center debt is its own asset class**: at least 20 high-yield project bonds in 12 months, often via obscure SPVs leased to CoreWeave, Fluidstack (Google-backed, building for Anthropic) or Nvidia itself; spreads and concessions are widening (The Information). Bank of England flags ~$450B of AI-related debt issuance by early September.
- **Counter-view:** Ed Zitron argues AI's GDP contribution is almost entirely GPU sales and construction, with flat ICT share of nominal GDP; Ramp's AI Index shows businesses using more AI and paying less for it.

## 2026-10-04: supply gates and custom silicon

[Three chokepoints (10-04)](2026-10-04-supply-chokepoints-cerebras-broadcom-memory.md). Cerebras' Feldman: HBM, CoWoS and TSMC 3nm cap accelerator shipments; wafer-scale sidesteps all three (SRAM, no interposer, 5nm). Analyst view: Broadcom ~75% of AI ASICs, Anthropic its largest custom-chip client in FY27, units ~10M in 2027 and ~24M by 2030 at rising ASPs. TSMC reportedly weighing a Texas fab for Musk's Terafab. Kepler (10-04) gives a rare full agent-benchmark bill: $777.72 for 858M tokens, 97.37% cache reads. Supabase raised $150M at $10.65B (10-03); a new analysis says 55.2% of money AI companies raise comes from other AI companies.


---

## 2026-10-05: the price of a committed B300 hour

[Process monitor and GPU-hour pricing (10-05)](2026-10-05-process-monitor-and-gpu-hour-pricing.md). DeepInfra DeepCluster: dedicated B300 clusters (256 to 5,000 GPUs) at $2.99/GPU-hr on 3 years and $1.98 on 5 years vs a $6.50 public-cloud reference; Batch API and Flex tiers at 20% off for latency-tolerant work. UBS: AI rack capacity ~104.5 GW/yr by 2030, Nvidia ~48% share, ASICs ~43%. SoftBank completed its final $10B tranche into OpenAI (total ~$64.6B, ~13% stake). Reflection (Nvidia-backed) reportedly committed $7B+ to compute through 2029 for an open-weight model. Commitment length is now the main lever on GPU price.


---

## 2026-10-06: subscriptions eat compute, and big customers ration

[Subscription economics (10-06)](../ai-industry/2026-10-06-subscription-economics-and-claude-pullback.md). SemiAnalysis: at Anthropic subscriptions are ~10% of revenue but can use 40%+ of inference compute, cutting blended revenue per MW by ~$36M; Anthropic's $200 plan is ~5x OpenAI's in API-equivalent value at the mid tier; OpenAI halved its $200 allowance and the new $500 tier adds only 21% more Astra. Microsoft cut projected internal Claude spend ($1B+) by over a third; Meta halved Claude Code seats to 30,000. Also: Nvidia is rethinking its AI Compute Partnership (credit support to GPU clouds for a revenue cut); US hyperscalers still rely on Chinese suppliers for batteries, cooling and optical transceivers because of lead times; DayOne Data Centers filed for a Nasdaq IPO; Firmus reserved half its A$5.5B ASX IPO for existing holders; the 128GB DGX Spark rose from $3,999 to $6,950 (memory pricing reaching desktops); Toshiba will spend ~¥60B to double datacenter HDD output by FY2027.

## 2026-10-07: switching on cost, and RL as the new sink

[Open MoE release day and cost switching (10-07)](../ai-industry/2026-10-07-open-moe-release-day-and-cost-switching.md). Harvey's margin went from ~50% to -50% on 20x token growth and recovered after moving to a Kimi K3-based model; open models run 40% of AT&T's AI workloads; Anthropic ends ~15% discounts past contracted volume. Beam's RL used 10,500 GB300s vs 6,144 for pretraining. SpaceX seeks $40B (Apollo-led) for Nvidia chips; Nvidia signed $140B+ of deals in two months.


## 2026-10-08: the cheap tier reprices and routing moves on-device

[Cheap-tier reprice (10-08)](../ai-industry/2026-10-08-cheap-tier-reprice-and-math-drop-grading.md). Claude Haiku 5.5 at $0.10/$0.50 per M (to 100K; 5x above), matching GPT-6 Luna, with ~1.25x more tokens per prompt from a new tokenizer; Sonnet 5.5 cache reads halved; monthly API credits for Max/Team. Microsoft moves routine Copilot work to a 3-bit on-device model on Nvidia RTX Spark PCs (128GB unified memory), shifting inference cost onto customer hardware. Rosenblatt: Nebius has ~250 MW active of 3.5 GW contracted. Arena: a cross-vendor router cost 38% more than one cheap model at equal quality ([routing page](../ai-routing/2026-10-08-routing-graded-jev-router-local-routing.md)).


## 2026-10-09: a revenue correction hits the chip index

[OpenAI ARR reset and chip dealmaking (10-09)](../ai-industry/2026-10-09-openai-arr-reset-and-chip-dealmaking.md). OpenAI's run-rate is near $50B, not $70B; the SOX fell 3.4%. Nvidia will invest in d-Matrix; Eliyan (chiplet interconnect) drew a takeover bid, aiming near $3B; Firmus scrapped a $5B IPO; Entergy warned AWS of peak-time curtailment in Mississippi. Also reported on X: Broadcom seeking $50B+ debt for OpenAI's custom chips, TSMC September revenue $16.1B (+55% YoY). Session-aware serving and NVMe KV reuse ([KV cache page](../inference-efficiency/kv-cache.md)) are the software levers against this capex.


## 2026-10-10: cost of intelligence, demand side

Nathan Lambert predicts near-exponential decline in the effective cost of intelligence as agents optimize verifiable serving metrics, with Jevons-style demand growth ([industry, 10-10](../ai-industry/2026-10-10-engineering-acceleration-and-agent-platforms.md)). Same week: OpenAI seeks $30B+ at $1.4T on ~$50B ARR; SoftBank seeks up to $100B from Gulf investors; AMD chases HBM4 supply in Korea for MI450 (432 GB/GPU); Ai2 runs 2-3x oversubscribed H100/B200/B300 clusters and moved to GPU-time budgets.


## 2026-10-11: where inference dollars actually go

- **[Token spend and process research (10-11)](2026-10-11-hyper-na-kilolayer-nand-and-token-spend.md).** OpenRouter's public stats convert to ~$1.5B annualized (~1% of inference by dollars): Anthropic 36% of spend, OpenAI 18%, open weights 26%. SemiAnalysis estimates Anthropic's inference at ~88% blended post-compute margin with subscriptions near 50%, so subscribers get ~4x the compute per dollar of API buyers. A circulating (unsourced) claim says average token prices fell 50%+ since May mostly through mix shift to open models.
- **Supply book:** Anthropic's reported ~$585B of compute across 14 suppliers; Google's TPU deal runs ~$40B/yr vs Amazon's ~$10B/yr.
- **Vertical move:** [Nvidia in talks to acquire or fund Reflection AI](../ai-industry/2026-10-11-arxiv-cap-nvidia-reflection-and-the-revenue-gauge.md) ($25B), a second chip-vendor step into the model layer after Groq.
- **Shift:** the falling cost of intelligence that Lambert predicted (10-10) is arriving through routing and mix, not list prices.

## 2026-10-12: utilization as the asset, and a reverse auction on top

- **[Amazon-Decart talks, ~$7B (10-12)](2026-10-12-decart-trainium-and-agent-cpu-demand.md).** Decart's stack moved real-time video from 26 fps on GPUs to ~101 fps on Trainium; Amazon is buying the software that fills its own silicon. Third chip-side buy of a model/software team in two weeks (AMD-World Labs, Nvidia-Reflection talks).
- **CPU side:** Vera projected at ~$60B by 2028 on agent orchestration demand; Nuvacore raising at $2.5B for data-center CPUs.
- **[Inference reverse auction (10-12)](../ai-industry/2026-10-12-inference-reverse-auction-and-capability-funnel.md):** easy capital, neolab spare compute and one-line switching keep pushing hosted-inference prices down; swarms route narrow jobs to the cheapest passing model and force metered pricing.
- **Shift:** price per token falls from three directions at once: mix (10-11), utilization software (Decart), and provider competition.


## 2026-10-13: tokens per watt at OCP, and the capital wall

- **[OCP 2026 / Maia 300 (10-13)](2026-10-13-ocp-2026-maia-300-and-tokens-per-watt.md):** Microsoft makes Maia its primary inference silicon from 2027 (claimed 40% more tokens per MW than GPUs; 96 chips, 167 kW, 27.6 TB HBM per rack); NVIDIA opens Vera Rubin rack designs (MGX 1.2, 250 kW racks); Meta's 102.4T IcePack network; AMD Helion CPU-first agent rack with a token router; Navitas 800V-to-12V boards (~15 MW per GW from 1.5 points of efficiency).
- **Capital, not power:** Eric Schmidt ($50B per GW) and Broadcom's Hock Tan both say financing is the next limit; Bain's Bridge Data Centres upsizes a loan to ~$6.6B; a16z and General Catalyst buy compute for portfolio companies ([industry 10-13](../ai-industry/2026-10-13-industry-roundup-reflection-taste-and-capital.md)).
- **GPU lifetime:** Zuckerberg says an H100 is worth more now than a year ago, supporting longer depreciation for neoclouds.
- **Shift:** the efficiency metric quoted by vendors moved from FLOPs and HBM capacity to tokens per watt, measured at rack level. No independent cross-vendor benchmark exists yet.


## 2026-10-14: capacity for state, EUV sold out, the reread priced

- ASML Q3: record €11.7B, guidance €44-45B (raised a third time), 2029-2030 slot requests, short through 2028 after a 30% EUV increase, memory about half of system sales ([industry](../ai-industry/2026-10-14-industry-roundup-argon-asml-and-agent-security.md)).
- Intel D270 (480GB LPDDR5X, 1.5 TB/s) and Credo/AMD Weaver bet on capacity over bandwidth; the disaggregation thread argues linear-attention layers belong on cheap silicon ([shorts](../inference-efficiency/2026-10-14-efficiency-shorts.md)).
- IBM's open agent factory cost $26 vs $299 because of a 98% prefix-cache hit at ~$0.11/M; Argon prices cached input at $0.10/M. Microsoft asks Azure for 20% cost cuts; CoreWeave -15%.

## 2026-10-15: foundry margin up, lessor credit down

[TSMC Q3 and neocloud credit (10-15)](2026-10-15-tsmc-q3-and-neocloud-credit-stress.md). TSMC: $46.7B revenue (+41%), Q4 guide $53.3B, 58% operating margin, 79% of wafer revenue at 7nm and below, new Tainan 3nm fab for 1H 2028. CoreWeave: 2032 bonds below 85 cents (~15% yield), Q2 interest $640M vs loss $626M; stock -15.5%; Gartner quoted at "80% of neoclouds fold." Anthropic: $1.70 revenue per $1 compute (compute ~59% of revenue), Q3 $16.8B. **Shift:** rent accrues to the scarce layer (wafers, EUV); leverage sits with the commodity layer (rented GPUs).

## 2026-10-17: a public MFU number, and the remote cache's break-even

- **MAI-Base-2** ([page](../llms-foundation-models/2026-10-17-mai-base-2-reflection-beam-glimpse.md)): 2.8T-A80B, 16,000 GB200 for 38 days at 21% average MFU and 89% goodput. Efficiency vs DeepSeek-V4-Pro-Base (4.2-12.3x) is fitted, not measured.
- **Remote KV tier** ([page](../inference-efficiency/2026-10-17-remote-kv-tier-slower-than-gpu.md)): on B300 a cache hit must beat 2.53 GB/s and ~17K tokens to beat recompute. Faster GPUs make cache tiers harder to justify.
- **Memory supply:** Elon Musk says the memory shortage worsens in 2027 and HBM is "a tougher hill to climb" for China; HBM projected at ~30% of DRAM wafer capacity next year (via X). Taiwan to fund up to $4B Texas park for Nvidia/TSMC/Foxconn suppliers. Nscale's ~$35B IPO hit by a six-month Norway build delay (6.4 of 30 MW live).

## 2026-10-18: rental prices up, neocloud stocks down

- **B300 rental rates rose more than 20% in a month** while Nebius, IREN and CoreWeave shares fell on fears GPUs depreciate too fast (investor commentary on X, 10-17; unsourced figure). Demand for open-model inference is cited as the driver, consistent with DeepSeek, Meta and Reflection all shipping open models this week.
- **Ben Horowitz: Amazon's CEO told him AI compute is sold out "beyond 2028."** Binding constraint is power, cooling and buildings, not GPUs.
- **HSBC: custom AI chips reach 57% of HBM demand by 2028**, with HBM growing from ~$64B (2026) to ~$280B (2028), so GPU HBM demand can still nearly triple.
- **a16z co-led Volta's Series A**, "the neocloud for Little Tech": cloud operations plus project finance so startups without financeable balance sheets can sign long-term capacity. The Information (10-17) reports a16z and General Catalyst racing to secure chips for portfolio companies.
- **Tension:** if compute is sold out to 2028 and rentals are rising, the market's depreciation fear is a financing story, not a demand story. Watch CoreWeave debt pricing.

## 2026-10-19: +50GW funded, neoclouds wobble

- **SemiAnalysis forecasts +43 to +50GW of 2027 datacenter capacity** on about $1T of binding 2026 leases and parabolic hyperscaler self-build starts; >24GW is in advanced construction at the top 40 campuses alone. Modular builds (AWS Project Houdini, DayOne ~9 months) and behind-the-meter power shorten timelines. Altimeter's Gerstner guessed 25GW ([summary](2026-10-19-semianalysis-datacenters-2027.md)).
- **Neocloud stress continues:** Microsoft exits Nscale's UK site over power delays; Firmus pulled its IPO; CoreWeave and peers fell ~20% in a week; Nebius has 5 GW contracted but ~0.6 GW live ([industry](../ai-industry/2026-10-19-industry-roundup-benefit-fund-neocloud-shakeout.md)). Musk says SpaceX cannot rent inference compute.
- **Meta's AMD co-design (1.5x over a direct port)** makes multi-vendor training credible ([summary](2026-10-19-meta-amd-mi350x-codesign.md)).
- **Shift:** the shortage now splits by builder. Hyperscaler self-builds are on schedule; debt-funded neoclouds absorb power and timing risk. SemiAnalysis hints memory and logic become the 2027-28 constraint.

## 2026-10-20: glut and shortage at once

- **Glut:** Business Insider: Amazon has warehouses of uninstalled GPUs and an "early rack receipt" program taking ~$3B a month ([roundup](../ai-industry/2026-10-20-industry-roundup-gpu-glut-or-shortage.md)).
- **Shortage:** Nebius B200 spot reportedly >3x in a week; IREN says 2026 is sold out and contracts are >2x last year; Anthropic reportedly seeks another 460 MW at Nscale Monarch after a $45B 6-year deal.
- **Reconciled:** the constraint is powered floor space. Chips pile up where buildings lag; powered GPUs get scarce. Consistent with SemiAnalysis (10-19).
- **Forecasts:** Morgan Stanley $1.58T 2027 spend incl. leases (Nvidia ~$690B, 44%); Gartner $6T 2027-30 with >$3.5T at write-down risk; Goldman: CoreWeave ~15% unlevered IRR even at zero GPU residual.
- **Utilization side:** [Meta Prometheus](2026-10-20-meta-prometheus-supercluster.md) reports >85% pre-training goodput and 47-54K GPU-hour MTBI; GB300 only 5-10% faster than GB200 on Meta's mix.
- **Memory decoupling:** Marvell's photonic modules place HBM/DDR up to 50 m from the GPU at hundreds of ns.


## 2026-10-22: prices up at the GPU, down at the market

[Industry roundup](../ai-industry/2026-10-22-industry-roundup-anthropic-s1-chip-selloff.md). DeepInfra raises GPU-hour prices from Nov 9 (A100 +67%, B200 +33%); Nebius B200 spot +55% in a day; AWS takes GB300 racks before it has power; SpaceX's compute-leasing segment hits $7.56B/quarter. Meanwhile SOX loses ~$2T over 8 sessions and CoreWeave falls 25% in a week. Anthropic's prospectus shows ~$9B H1 compute and $600B+ in commitments. SemiAnalysis: Ascend 950 ~A100-to-MI300X class; DSv4.1-Flash step gains only 1.32x from 2x compute. NVIDIA DSX POD: 6 months to 14 days onsite; Nscale MaxLPS +37% GPUs per power budget.

## 2026-10-23: the operator is the cost curve; capital gets pricier

- **[SemiAnalysis operator talk](../inference-efficiency/2026-10-23-serving-operator-gap-semianalysis-minimax.md):** ~50% output gap on identical B200s from stack choices alone; cost per accepted task is the metric; compute futures price GPU-hours, not delivered work.
- **Capital:** DeepSeek raised $15.9B; OpenAI closing $30B at up to $1.25T; Nebius $3.5B Citi facility at SOFR + 2.75%; SB Energy may push its IPO to 2027; SK Hynix paused Solidigm's IPO; Blackstone argues power scarcity raises existing-capacity value ([roundup](../ai-industry/2026-10-23-industry-roundup-deepseek-raise-agent-security.md)).
- **Power:** a Goldman Sachs figure circulating on X puts token demand up 24x 2026-2030 against roughly 2x available power; Google/Voltus 1 GW virtual power plant.

## 2026-10-24: sold out to 2028, memory carries the premium

- **AWS** sold out for 2026, mostly 2027, partly 2028 (Jassy), while calling inference "an order of magnitude too expensive"; **Nebius** could sell all 2027 capacity at current prices.
- **H200 vs H100 rent** (+160% vs +40%) prices memory, not FLOPs ([summary](2026-10-24-memory-premium-h200-micron-roadmap.md)).
- **Kimi K3.1 Pro** at $2/$10 per M tokens on 104B active of 2.8T, half of Opus 5.5 ([summary](../llms-foundation-models/2026-10-24-kimi-k3-1-pro.md)).
- **Trainium3** beats GB300 matmul MFU in the 1-100 GFLOP band ([summary](2026-10-24-semianalysis-trainium3-training.md)); the decode regime is where custom silicon competes.
- **Capital:** OpenAI lowered its valuation target for a $30B round; Instacart exploring a sale; VCs use LP side pools and warehouse loans for mega-rounds ([roundup](../ai-industry/2026-10-24-industry-roundup.md)).


## 2026-10-26: rent rises on old cards; credit closes on neoclouds

- **DeepInfra from Nov 9:** A100 $0.89 to $1.49 (+67%), H100 $2.90, H200 $3.49, B200 $4.89, B300 $5.89; serverless token prices flat ([summary](2026-10-26-gpu-unlock-and-rising-gpu-rents.md)).
- **Penalties and supply:** data center late fees $5M+/day; Nscale ~25K active of 461K contracted GPUs; transformers 160+ weeks; DRAM/SSD/ABF 2-5x normal lead times.
- **Credit:** Nvidia's AI-cloud exposure $171.5B; CoreWeave CDS ~1,082 bps; Musk says debt markets are "almost entirely shut off" for AI-only neoclouds.
- **Price war:** OpenAI discounts up to 90% to win Anthropic accounts ([roundup](../ai-industry/2026-10-26-industry-roundup.md)). Tokens are getting cheaper while GPU-hours get dearer, squeezing resellers.

## 2026-10-27: the first audited frontier-lab P&L

- **[Anthropic S-1](../ai-industry/2026-10-27-anthropic-s1-terra-capital-week.md):** H1 2026 revenue $16.3B, compute spend $8.9B (~1.8x revenue per compute dollar), adjusted operating income $1.6B, $450B+ cloud spending planned, ~$800B long-term commitments (The Decoder). Reported ~$121B SpaceX and ~$115B Google TPU commitments.
- **Token price down again:** GPT-6.1 Terra at $1/$5 per M tokens, about half its predecessor, matching Astra on Agents' Last Exam at one-tenth the per-token price.
- **Capital concentrates:** Meta up to $95B equity, SpaceX ~$40B Apollo GPU lease (off balance sheet), Anthropic up to $100B IPO, while Musk says debt is shut to AI-only neoclouds.
- **Governance meets the meter:** facility power data detects synchronous training at 96% / 1% FA ([summary](2026-10-27-power-metering-hbm4-cowos-networks.md)).

## 2026-10-28: the TPU goes merchant, memory pre-sold

- **[TPUs leave Google](2026-10-28-tpus-leave-google-memory-sold-out.md):** Oracle hosts TPUs from 2027; OpenAI plans to buy; Anthropic S-1: $114.5B Google Cloud, $125-150B more on TPUs, $161.2B TPU compute via Broadcom. Google claims up to 80% better perf/$ for low-latency serving and a no-rewrite TorchTPU stack.
- **Memory:** SK hynix 86% gross margin, DRAM ASP +28% QoQ, 5-year LTAs with 14 customers covering >50% of 2027-28; Chinese hyperscalers seek 10-year DDR5 deals.
- **Margins:** Anthropic reports 85% gross margin on serving existing models, $3.5B H1 FCF.
- **Capital:** Meta $97.5B equity (Nvidia $3B, AMD $1B); Broadcom $63B SPV for Anthropic; Physical Intelligence ~$20B; Onsemi-Ferric ~$1B ([roundup](../ai-industry/2026-10-28-industry-roundup.md)).


## Update 2026-10-29

Q3 earnings week ([summary](2026-10-29-cloud-earnings-gb300-rents-packaging-prices.md)): Google Cloud +103% to $30.7B with ~32B API tokens/minute; AWS sold out through 2027; Oracle calls FY28-29 peak capex; Deutsche Bank puts GB300 rents at ~$14/h vs $3.50 for H100; TSMC weighs a 10-20% CoWoS hike for 2027; CXMT HBM3E at 20-30% yields. Every layer is pre-sold or repricing upward, which raises the value of software efficiency (Jensen: 2x speed = 2x revenue while demand outruns supply).

## Update 2026-10-30

Vendor credit and memory margins ([summary](2026-10-30-china-export-catalogue-and-compute-finance.md)): Nvidia in talks to guarantee billions of Nscale debt for a 460 MW site backing a $45B Anthropic contract; Anthropic was 34.5% of SpaceX's Q3 revenue (up to $120.5B to 2029, but a terminable maximum, unlike hyperscaler minimums); Samsung Q3 operating profit ~$80.5B (+783%), HBM4 60% of HBM sales; DOE $5B loan for a 1.1 GW nuclear uprate pre-sold to Google/Meta/Amazon; Intel -20% after hours as its CEO says agents moved CPU:GPU from 1:8 to 1:4; China drafts licensing for exports of models, agents and chip designs. Mistral Large 4's API price halved; Agent Arena prices models per task.


## Update 2026-11-01

Physical scarcity vs capital wariness ([summary](2026-11-01-gpu-rents-up-neoclouds-down.md)): B300 rents +52% since May while neocloud stocks fell 46-75%; revenue per MW varies 3x; hyperscalers hold $3T+ in data-center commitments ($1.3T leases); Meta modeled at 26GW by 2030 with $171B annual depreciation (S&P outlook negative); Baseten raising ~$2B at up to $30B; OpenAI closed ~$11B of $30B.

## Update 2026-11-02

Politics as a supply shock ([summary](2026-11-02-datacenter-backlash-midterms-2028-buildout.md)). SemiAnalysis: ~3/4 of 2027's 33.8 GW (top 20 states) already under construction; the 2028 fight is over 62.2 GW of US net additions, 70% in 13 states, 10 electing governors on Nov 3. Exposure ranges from ~5.7 GW (conditions-only winners) to ~30 GW (pause winners). Texas (~30% of 2028 GW) has frozen TCEQ permits since Sept 21. The Information counts pause backers in 21 of 36 races. Google's data-center energy head puts orbital DCs at up to 100x terrestrial cost.

## Update 2026-11-03

The bill comes due ([summary](../ai-industry/2026-11-03-lab-finances-and-cost-deflation.md)). Anthropic Q3 ~$17B revenue (+47% QoQ), $23.3B net loss, $895.4B compute commitments ($447.5B before 2031; $161B Broadcom leases, $121B Google). OpenAI round cut to ~$20B at $1.25T. Big Tech CDS highest since 2021 (Oracle 288bp record, $20B raise filed); Blackstone sees Anthropic at double-B. Cipher HPC rent ~88% gross margin with 6% project debt vs CoreWeave bonds near 15%: lenders price GPU depreciation risk, not demand. AMD MI355X served Kimi K3 at $0.15/M tokens vs $0.22 on GB200 NVL72 (InferenceX). Marvell to buy Lumentum (~$80B all-stock). Narayanan's thesis: cost per capability falling 10x+/year erodes the margins that fund compute.


## Update 2026-11-04

SpaceX as the largest AI cloud ([summary](2026-11-04-spacex-ai-cloud-and-china-memory-loophole.md)). SemiAnalysis: the 2027 target is ~13GW (up from 10GW), with 3.6GW under construction and >9GW identified. Retrofit times went 122 to 91 days, a greenfield site targets ~4 months, and >8GW is behind the meter. Around it: Nvidia tells clouds to limit China exposure (reportedly 51%+ non-Chinese), SambaNova SN50 decode RDUs ship in Supermicro disaggregated racks (10,000 chips; B first close at B), and AMD guides +66% YoY this quarter and >80% next year. Anthropic tells IPO investors (at a valuation of about .5T) that a 15-person chip team designs with Claude; Synopsys and Cadence fell up to 4% on the report.


## Update 2026-11-05: power becomes political

Midterms: in 12 states the winning or leading governor candidate backs a data-center pause; voters rejected new data centers in 40 of 41 local measures; CoreWeave -9.9%, Nebius -6.7% while hyperscalers rose. Apollo finances the SpaceX Vera Rubin lease ($40B); Microsoft underspent capex ~$5B on late rented capacity; Anthropic's S-1 shows ~$895B of commitments. [Summary](2026-11-05-cuda-13-5-rubin-and-midterm-compute-shock.md) · [Industry](../ai-industry/2026-11-05-anthropic-s1-coding-tool-m-and-a-midterms.md).


## Update 2026-11-06: a second source for agent serving, and the rout

[TPUv7 on AgentX](2026-11-06-tpu-ironwood-agentx-semianalysis.md): FP8 is 1.67x GB300 FP4 per dollar on Qwen3.5-397B and 1.2-2.7x B200/B300/MI355X on GLM-5.2, while native FP4 keeps GB300 ahead by up to 3.6x; Rubin previews are 4.3-5.6x TPUv7 on Kimi K3. [The rout](2026-11-06-halley-optical-control-plane-and-chip-rout.md): SOX -12.3%, Nvidia -9.3%, with Goldman estimating moratoria could touch about 45% of planned capacity. The Information notes 2027 facilities mostly have approvals, so the hit lands in 2028+. IREN's new contract has 90% GPU prepayment. Halley recovers 3.3-14.7% of capacity in simulation. [SIMPLE](../inference-efficiency/2026-11-06-simple-law-energy-cost-inference.md) adds the energy side: agentic requests cost 13.0x.


## Update 2026-11-09

[China's Stargate](2026-11-09-semianalysis-china-stargate-inner-mongolia.md): 120MW in under a year at about 1/5 US cost; rents ~$40/kW/month, capex <$3M/MW, power ~$0.055/kWh, thin IRRs; 800V DC live. Microsoft ends rented Oracle H100s while IREN re-contracts H100s at 2x: fleet value now tracks memory per NVLink domain. [Reshard](2026-11-09-nvidia-reshard-rl-weight-refit.md) and [CHARM+](2026-11-09-charm-plus-cross-hardware-ring-attention.md) show trillion-scale training is communication-bound.


## Update 2026-11-07: the post-midterm reset

[Summary](2026-11-07-tsmc-3d-dram-and-the-rebound.md). Data centers lost 40 of 41 ballot measures in ten states (AI Breakfast count); chips bounced 6-10% the day after the SOX's 12% fall. Microsoft declined to renew its 2023 Oracle server rental and passed on doubling its Nscale Texas deal. The CME delayed GPU rental futures a second time (60 days, at the CFTC's request), so compute price discovery stays off-exchange. Capital still flows to labs: Thinking Machines is closing $5B at a $40B pre-money led by Accel, and OpenAI closed $11B of its round at $1.25T. Anthropic proceeds with its IPO roadshow as investors talk the valuation down from about $2T toward $1-1.5T.


## Update 2026-11-08: the generation premium

[Summary](2026-11-08-gpu-generation-rent-gap.md). Deutsche Bank estimates SpaceX exits 2026 at $77B ARR from contracted compute (893K NVIDIA GPUs, 1.6GW, ~$11B/yr from Google) and prices GB300 hours at ~$13 vs ~$3.50 for H100, a ~3.7x generation premium. A Dutch bank is offloading ~$500M of data center loans including Stargate/CyrusOne exposure. Google committed $15B to Malaysia data centers as US local politics turn against builds. Memory per NVLink domain, not FLOPs, explains why H100 capacity reprices down for frontier MoE serving.

## Update 2026-11-10: demand holds while governance risk hits Nvidia

Nvidia closed down 4.3% on 11-09 as AMD rose 13% and Broadcom 8.8%, while reported B200 rental rates were up 74% over three months and US computer and chip imports ran at a $1.04T annualized pace. Anthropic took over OnePWR's 1.7GW Caterpillar generator order for $3.4B to buy a two-year queue position, which marks generators as the binding constraint. A new export-control push targets remote GPU access and lithography tooling. On the demand-reduction side, [LowRAM](../inference-efficiency/2026-11-10-lowram-kv-value-amortisation.md) (26.9x composed KV compression) and [AutoCompress](../inference-efficiency/2026-11-10-p2-mopd-autocompress-hires.md) (120B to 74B to fit one B200 at 128K) both cut memory per served session.


## Update 2026-11-11: older GPUs reprice upward

[CoreWeave Q3](2026-11-11-old-gpus-reprice-coreweave-lambda.md): Ampere and Hopper contract pricing rose 30-50% and now exceeds original rates, while revenue grew 168% to $3.66B and interest expense ($846M) swamped adjusted operating income ($379M). Anthropic's amended S-1 makes a $34.9B Lambda lease cancellable; SoftBank wrote off $3.7B in datacenter advance payments. This cuts against the 11-08 generation-premium reading (H100 spot sliding toward $3.50/hr): long-contract prices are rising on scarcity even as the newest parts command premiums.

## Update 2026-11-12: Nvidia leadership risk, the remote-access rule, chips changing hands

[Nvidia CEO crisis and remote-access rule](2026-11-12-nvidia-ceo-crisis-remote-access-rule.md). Nvidia's board met to consider ousting Huang; the stock is down about 26% in a month, and Nvidia is one of seven anchors in Anthropic's $26B IPO placement. Commerce is finalizing licenses for Blackwell-class exports to seven more countries to stop remote access by Chinese firms. AMD paid $2.9B for Taalas (weights hardwired into silicon). Inference resellers are buying their own chips because leases are short. Ramp's October AI spend grew just 1.65%, so scarcity is on the supply side while enterprise demand growth slows.


## Update 2026-11-13: the Jensen put

[Nvidia without Jensen](2026-11-13-nvidia-without-jensen.md). Huang resigned 11-12; Kress interim. SemiAnalysis: $530B gross off-balance-sheet guarantees (from $184B a quarter earlier), $36B neocloud take-or-pay floors, $99B equity book; supply commitments $119B to $279B in a quarter, mostly memory; estimated 2027 HBM4 $3.0-3.3/Gb for Nvidia vs $3.7-4.1 for others; over 70% of 2028 capacity could be non-Nvidia. Kress had resisted a $250B OpenAI backstop (about $100B granted). Nvidia's $140B two-month deal spree, including $10B for Anthropic's IPO, is now in question. Cerebras added Azure (RPO $26.1B).

## Update 2026-11-14: financing becomes the constraint

[AI financing under stress](2026-11-14-ai-financing-stress-after-huang.md): Fed stability report counts $680B of AI infrastructure debt and $3T+ in leases and guarantees, names GPU-maker guarantees to investees "circular financing". Nvidia's $500B GPU-debt plan with six asset managers has produced no deals. Nscale lost $1.69B on $307.5M Q3 revenue; CoreWeave seeks $9B in prepayments. Counter-move: Anthropic's 15-year, 910 MW, ~$28B Riot lease; IPO ~6x oversubscribed. Early evidence for the 11-13 prediction that the backstop book grows more slowly under Kress; 11-17 earnings is the test.


## Update 2026-11-15: open models without a patron; custom silicon's watt-dollar edge

[Open-source AI without Jensen](../ai-industry/2026-11-15-open-source-ai-without-jensen.md): Lambert argues scarce chips keep open models at high serving margins, so closed labs with scale win, and Huang's exit removes the open ecosystem's political protector. Goldman: about $3.8T of Nvidia/Broadcom/AMD-linked AI infrastructure through 2028, Nvidia 63% of dollars but 47% of gigawatts, Broadcom 21% and 31%. JPMorgan: hyperscaler capex above $2T by 2028. Street memory pricing (unverified): DRAM about $25/GB above HBM at about $20/GB. Anthropic compute commitments near $901B pre-IPO.

## Update 2026-11-16: memory margins, lease duration, and non-Nvidia frontier training

- **HBM4 economics (Bernstein via X):** about $6-7/GB to make vs about $20/GB selling price, roughly 65% gross margin. Nearly half a 32GB stack's cost is base die, packaging and test, not DRAM; going 8-high to 16-high doubles capacity and cuts cost/GB about 13%. Packaging and test (TSMC, Teradyne) capture a growing share.
- **Compute priced by contract length:** five-year leases (IREN, CoreWeave) at about $20-25 per watt-year vs $40-50 for short-term capacity; Nebius's 2026 base near $12. Guaranteed access is priced like the GPU itself. Unverified market commentary, but consistent with the 11-13/11-14 backstop thread.
- **Meituan LongCat-2.5 (1.6T MoE) trained entirely on Chinese hardware**, sample deployment on 194 Huawei Ascend chips, 88.4 on Terminal Bench ([The Decoder](https://the-decoder.com/meituan-releases-a-1-6-trillion-parameter-agent-model-that-never-touched-an-nvidia-gpu/)). First frontier-adjacent open model with an explicit no-Nvidia training claim.
- **Power:** Envision Energy runs an 800V DC data-center power system in Ulanqab ahead of Nvidia's next-gen rollout ([The Information](https://www.theinformation.com/articles/chinese-energy-company-outpacing-u-s-ai-power-technology)). Samsung adds $1.9B to its Austin fab for SpaceX Starlink chips.
- **Nvidia:** Q3 FY earnings on 11-17 with interim CEO Colette Kress; Megaspeed reportedly brokered about $12B of Nvidia orders for China; a petition to reinstate Huang passed 100,000 signatures (5,248 self-identified employees).

## 2026-11-17 update: Rubin's first numbers and the IPO compute bill

- [Vera Rubin MLPerf](2026-11-17-vera-rubin-mlperf-sc26.md): up to 2x per GPU over GB300 in Training v6.1 (DeepSeek-V3 in 4.14 vs 8.03 min at 1,024 GPUs); provisional Endpoints claim of 10x+ throughput per kW rests on very different concurrency points (1,024 vs 48 users).
- Anthropic's IPO filing lists $900.9B of compute commitments through 2045; Amodei buys "on the low side" and tops up on spot. OpenAI commits 457 MW of AMD MI455X via TensorWave (~8% of its 6 GW AMD deal). Telus exits two Vancouver AI data centers (63,000 GPUs, 163 MW) over local opposition. Morgan Stanley projects inference at 72% of AI infrastructure spend by 2030.

## Update 2026-11-18: old GPUs re-lease at 2x

[Nvidia Q3](../ai-industry/2026-11-18-nvidia-q3-board-and-anthropic-ipo.md): revenue $115.8B (+103%), data center $107.6B, AI clouds/enterprise +195%; Q4 guide $130B ex-China. Kress: Hopper recontracting at ~2x original prices, B300 rates +60%, fleets fully utilized. Strongest evidence yet against the depreciation bear case. Counterweights: reported inference share loss to AMD and TPUs (TorchTPU open-sourced), a $480M ByteDance-Malaysia GPU loan frozen by the remote-access rule, Apple locking 4-5 year DRAM supply at market prices. Anthropic guided toward ~$1.5T at IPO.


## Update 2026-11-19: $900B of commitments, cache-priced tokens, $2,400/day researchers

- Anthropic priced its IPO at $83 (about $81B raised, ~$1.5T value) against $900.9B of infrastructure commitments and an $81B run rate; Big Tech Q3 capex $230B (+118%), four hyperscalers now above operating cash flow ([summary](../ai-industry/2026-11-19-anthropic-ipo-and-ai-research-acceleration.md)).
- OpenAI's median researcher uses ~$2,400/day of tokens at list price (top 10% >$23K) for only +68% experiments; CodeRabbit spends ~$150 per PR; Salesforce caps staff at $100-1,000/month. Token spend per unit of output varies by 100x across firms.
- Training-side utilization: DaisyRose's RL trainer at 37% MFU vs 16% for the open Megatron-based one; textbook FLOP-based fine-tune time estimates score R² 0.31 on 272 production runs ([shorts](../inference-efficiency/2026-11-19-efficiency-shorts.md)).
- China Telecom trained 285B Xing4 on 8,192 Ascend 910C NPUs, no CUDA, as BIS was reported to have rushed H200 licenses and Tencent said the remote-access rule "sets everyone back" ([summary](2026-11-19-ascendgym-and-xing4-ascend-stack.md)).

## Update 2026-11-20

Ramp: token prices -21% in six weeks while usage hit a record; Anthropic ~59% of business token spend. Hopper GPUs reportedly recontracting at up to 2x original prices. OpenAI's 90th-percentile researcher at ~$23K of tokens/day (+105% since September). Moonshot scrapped a $150M B300 rental in Indonesia under the new remote-access rule. Streaming DiLoCo cuts cross-site training traffic 65x (needs ~1.3 Gbps vs ~85 Gbps for data parallel on Qwen3-32B), the training-side answer to siting limits ([plumbing](2026-11-20-training-and-serving-plumbing.md)). ANT closed day one at $97.17 ($1.76T).

## Update 2026-11-21: the market prices the commitment gap
- Nasdaq -5.28% on 11-20, SMH's worst week in 25 years, Nvidia -13% on a reported SEC accounting inquiry; ANT back near its $83 offer. SpaceX paid 8%+ on $32B of debt backed by about $47.3B of Rubin GPUs. SoftBank explored a ~$1T SK Hynix buyout. OpenAI Q3: ~$10B revenue, $10.9B operating loss. ([summary](../ai-industry/2026-11-21-ai-selloff-nvidia-sec-probe-hynix.md))

## Update 2026-11-22: acquisitions priced on tokens per kilowatt
[Summary](../ai-industry/2026-11-22-decart-oracle-together-breach-and-chip-policy.md). Amazon is nearing a ~$7.5B Decart purchase (about 2x its $4B valuation), reportedly for its ability to get more tokens per kilowatt out of Trainium. Oracle says funding for its OpenAI contract is complete (~$20B equity and debt). François Chollet notes GPU spot prices keep rising and capacity is hard to secure even as chip stocks fell into correction, which supports the 11-21 read that the selloff is about financing risk, not demand.

## Update 2026-11-23: supply bottlenecks named, power campuses, and a two-sided market read
[Summary](../ai-industry/2026-11-23-inference-supply-chain-and-market.md). Cerebras's Feldman: HBM, CoWoS and TSMC 3nm cap accelerator shipments; wafer-scale on 5nm avoids all three. Amazon's 4.4 GW Homer City campus (36 buildings, former coal site). Hopper re-contracting at ~2x with cloud backlog +$500B (bull read) against Citi's grim note and Friday's 12-16% AI-stock falls. J.P. Morgan: hyperscaler capex ~$800B (2026) to ~$2T (2030).

## Update 2026-11-24
[Nvidia reinstates Huang; Megaspeed on Entity List; Marlowe $277M seed on AMD/Etched inference](2026-11-24-nvidia-reinstates-huang-megaspeed-marlowe.md). NVDA +31% to $164.92 after a 48% drawdown. Money keeps flowing to inference stacks that avoid Nvidia and HBM (Marlowe; Amazon buying Decart's chip software for Trainium). xAI rents compute to Anthropic (~$3.1B/month) and Google (~$800M).

## Update 2026-11-25: the first cooldown signal, and a stalled Jevons curve
- [Chip glut, Anthropic below IPO, Jevons](../ai-industry/2026-11-25-chip-glut-anthropic-below-ipo-jevons.md): the Huang-reinstatement rally reversed in one session. Nvidia fell about 6-8%, CoreWeave and Nebius dropped 11% each, and **Anthropic closed below its $83 IPO price** while the Dow rose, so the selling was specific to AI compute. The Information's trigger: a SemiAnalysis report the same day saying "we are starting to see signs of a broader pricing cooldown" in the Nvidia AI-chip market, citing SpaceX price cuts. After months of glut speculation without evidence, this is the first supply-side datapoint, and it sits directly against this page's 11-23 bottleneck thread. Both can be true: newest parts tight, current generation softening.
- **Demand side is the bigger question.** Ramp card-spend data (via Garry Tan) suggests the Jevons paradox has stalled for AI: cost per unit of intelligence keeps falling while spend no longer rises to match. Every efficiency result this wiki tracked in the past week assumed cheaper inference means more inference. If that assumption breaks, efficiency work lowers the bill instead of expanding the market, which changes who captures its value.
- Counterweight: **Dell's revenue more than doubled** and beat its own guide by nearly $6B on AI data-center demand. Hardware revenue is still at records while chip prices may be cooling.
- Funding concentrates further: per Goldman's Jane Dunlevie, the **top 10 private companies went from $1.1T to $2.6T combined valuation in one year**. Every completed 2026 IPO (Anthropic, SpaceX, SK Hynix, Cerebras, Lime) was trading below issue as of Tuesday, the fifth weak IPO year in a row, with OpenAI queued for 2027.

## Update 2026-11-26: the credit side
- [S&P CreditWatch on Nvidia, CoreWeave bonds near 18%](../ai-industry/2026-11-26-nvidia-creditwatch-china-curbs-week47-chips.md), alongside Nvidia's record $115.8B quarter (Vera Rubin shipping) and Dell's $132.3B AI backlog. Reading with 11-25's pricing cooldown and Jevons stall: newest parts tight, leveraged older capacity repriced. Commerce's rule on offshore data centers plus anti-distillation leave DeepSeek ~9 months behind by its own estimate.
- Anthropic's Rust rewrite cut ~70% CPU per API request ([summary](../inference-efficiency/2026-11-26-anthropic-messages-api-rust-migration.md)): front-end CPU is a real capacity line at frontier traffic.

## Update 2026-11-27: HBM forecast, power shortfall, export-control fallout
- Goldman (via X): HBM market ~$60B (2026) to $200B (2027) to $237B (2028), driven by demand +66% and near-doubled prices in 2027; custom ASICs forecast at 44% of HBM demand by 2028. UBS: 76GW of AI data-center demand by 2028 against ~50GW of available power. JPMorgan: ~$456B of data-center financing tied to six companies (Amazon and Oracle ~$117B each).
- Nvidia halted AI server shipments to Malaysia, Singapore, Thailand and Indonesia under new Commerce licensing (Nvidia booked $104B via Singapore in 2025); dealers are seeking buyers for thousands of B300s. CBS traced Nvidia chips to Chinese-owned US "preferred partners". [AIChipBench](2026-11-27-aichipbench-stateful-rtl-agents.md) adds a research note: agent-written accelerator RTL fails on stored state, 45 of 69 accepted designs fail held-out.

## Update 2026-11-28: half the HBM, the best margin
- [Trainium3 inference on InferenceX](2026-11-28-semianalysis-trainium3-inference.md): best perf per TCO dollar of any shipping part except Vera Rubin; modeled 73.5% gross margin at 135 tok/s/user vs 53% for GB300 + SGLang, with 17% of Blackwell Ultra's FP4 flops and 144GB HBM (half). Decode is memory-bound and Trainium3 has 61% of GB300's bandwidth at ~30% of TCO. SemiAnalysis's "Short King" thesis: extra HBM capacity must buy throughput at the target latency or it is waste. Jassy: Amazon's chips business is a $25B+ run-rate and most of Bedrock runs on Trainium.
- Tension with the 11-27 Goldman HBM forecast (price-led growth to $200B in 2027): if inference parts win with less HBM per chip, price, not capacity, carries the forecast.
- Export-control leakage: banned Blackwell found in a Shanghai data center (Bloomberg); Singapore negotiating to keep access ([roundup](../ai-industry/2026-11-28-trainium-bedrock-sap-openai-apple-blackwell-shanghai.md)).

## Update 2026-12-02: decode silicon splits off
- [Ironwood, GTC DC, re:Invent](2026-12-02-ironwood-moe-gtc-dc-reinvent.md): Amazon's Trainium3SR decodes from SRAM (Ergo 2,200 tok/s) while Trainium3 prefills; NVIDIA prefills for Cerebras under Dynamo; Groq 3 LPX serves decision models at P95 within 2% of median. Follows the 11-28 Trainium3 finding that decode economics are bandwidth per TCO dollar. Countersignals: falling GPU rental rates and server inventory (possible 2027 glut) against Dell's $132.3B backlog and record Korean chip exports. Ironwood trains DeepSeek-V3 on 8,192 chips at 74% scaling efficiency with all-gather/reduce-scatter expert parallelism.

## Update 2026-12-03
[Summary](2026-12-03-ironwood-batch-split-high-na-memory-squeeze.md). Ironwood Part 2: batch-split scheduling (two interleaved half-microbatches) hides EP token traffic and FSDP weight traffic at one sequence per chip; DeepSeek-V3 at 8,192 chips reaches 3,689 tok/s/chip, 45% EMFU (57% at 2K). Meta nears a ~375 MW five-year TPU lease from the Google-Blackstone Crux venture. OpenAI's 2026 burn tracks $45B (80% over plan). Runpod lists B300 on demand at $10.49/GPU-hour.

## Update 2026-12-04: merchant Trainium, fungibility, and power as the constraint
- Annapurna now reports to Andy Jassy outside AWS; Trainium3 external sales next year; SemiAnalysis says Trn3 beats GB300 on perf per dollar on InferenceX; Trainium4 is 10x Trn3 compute in 2H 2027 ([summary](2026-12-04-trainium4-trellis-4bit-trn3sr.md)).
- Fungibility premium (X analysis): specialized prefill/decode silicon must beat the value of reallocating general GPUs between training and inference. Trn3SR is the test case.
- Power-limited buildout: SambaNova argues post-midterm datacenter moratoriums make already-powered sites the scarce asset and tokens per watt the metric; Ed Zitron notes CoreWeave's $4.3B Meta-backed GPU loan sits on Applied Digital sites still needing ~$10B of unraised debt. The Information reports AI startups quietly reselling compute they over-committed to.
- Tesla Terafab: first test chip from Giga Texas targeted June 2027, volume late 2028, a stated ambition of 1M wafers/month after 2032 (X, single source).

## Update 2026-12-05: remote access controls, debt drought, flat revenue
- [BIS remote-access rule](2026-12-05-bis-remote-access-rule-gpu-smuggling.md): SemiAnalysis estimates over 1.5GW restricted NVIDIA chips reached China and over $12.58B of AI cloud business delayed or cancelled.
- The Information: data center project bonds have dried up; Core Scientific took a $1.125B bridge loan; AMD has $13.3B future lease payments and $7.7B of guarantees. OpenAI run rate reportedly flat near $50B; NVIDIA delayed its 10-Q citing material weaknesses. Rapidus 2nm AI volume slips to fiscal 2028.
- NVIDIA fleet data: 17.2% average Tensor Flop Utilization for LLM training over 54.8M GPU-hours.

## Update 2026-12-06: rental prices point two ways
SemiAnalysis: B300 and GB300 contract prices eased 10% month on month in November, a first for many contracts (opening post of a three-part thread only). SpaceX (Musk): large well-networked blocks are rising, blocks under about 5,000 GPUs with weak networking are falling. One account reports five-year deals at IREN, Nebius and CoreWeave at $22M to $25M per megawatt a year versus about $10M a year earlier (single source). Reconciliation hypothesis: interconnect-rich clusters tighten while commodity capacity loosens, and serving-efficiency gains (NIM tuning, suffix decoding) reduce GPUs per token. Unresolved. Also: Micron is "pretty much out of mobile NAND" for data center SSDs; TSMC Arizona total reported as $365B by CNBC but $265B by a spokesperson per another post.

## Update 2026-12-07
- Rental split continues: Musk reports very high offers for large, well-networked clusters ([post](https://x.com/elonmusk/status/2129718744012218491)). No second price index yet to set against SemiAnalysis's November easing (12-06).


## Update 2026-12-10

Nscale paused a West Virginia site Anthropic plans to use, citing financing, and dropped its Anyscale deal. Nvidia's 10-Q discloses a backstop for unsold neocloud capacity. Broadcom AI chip revenue rose 245% to $22.3B. [Digest](../daily-digest/2026-12/2026-12-10.md)


## Update 2026-12-11

[Nvidia rent-not-sell](2026-12-11-nvidia-rent-not-sell.md) for regional clouds (scope undefined). Nscale and SB Energy IPOs delayed. Meta reports software alone doubled GB300 pretraining throughput.

## 2026-12-20: share prices against earnings

[Valuation split](2026-12-20-semiconductor-valuation-2027.md): SOX -36% (6 Oct to 20 Nov) against Q4 semiconductor earnings forecast +131%; Micron guides about 87% gross margin.


## Update 2026-12-21

[SemiAnalysis on Inner Mongolia](2026-12-21-inner-mongolia-datacenters.md): about 34GW committed, 4GW delivered, $0.055/kWh, grid connection the expected 2027 limit. OpenAI's lenders reportedly want three-year rather than five-year loans.

## Update 2026-12-24

[Export Controls Modernization Act](2026-12-23-export-controls-modernization-act.md) awaits signature. It covers chipmaking tools, remote GPU rental (February 17 compliance) and distillation. SemiAnalysis warns of rare-earth retaliation. Small neoclouds now borrow at about 15% (Corvex), more than twice the implied yield on CoreWeave's $4.3B financing.

## Update 2026-12-25

[LLM agents beat commercial EDA tools from scratch](2026-12-25-agent-written-eda-tools.md): An agent given design files and a C++ compiler wrote its own chip layout tools and refined them using checker scores. Reported to beat OpenROAD and a commercial tool on all five metrics across 7 RISC-V designs at 2 process nodes. Caveat: Seven small designs are far from a production chip. Read from the abstract and feed summary only.


## Update 2026-12-30

[Export Controls Act and week 52](2026-12-30-export-act-week52-semiconductor.md): Blackwell sales to China banned from early January. Oracle is borrowing up to $15.7B from Broadcom to buy OpenAI's Jalapeño chips ([The Information](https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips)). OpenAI reportedly burned $13.5B in its latest quarter.
