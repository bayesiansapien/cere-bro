# Micron's record quarter, HBM sold out for 2027, and Nvidia's Vera Rubin revenue share

**TL;DR.** Micron's fiscal Q1 2027 report (Dec 17) was a record yet the stock disappointed. HBM (high-bandwidth memory, the stacked DRAM beside AI chips) is sold out for 2027 with pricing locked. Micron expects the HBM market to triple to about $200B next year and DRAM plus NAND to reach about $1 trillion in 2026. Sources are X market commentary quoting the earnings deck, so numbers are secondhand. Raw: X feed captures 2026-12-17/18.

## Claims from the feed

- Micron added over $9B of quarterly revenue and guides to add about $4.4B next quarter, roughly $700M below expectations. The market read: growth is rate-of-change slowing even though levels stay high.
- HBM3E needs about 3x the wafer capacity of conventional DRAM per bit, and HBM4E about 4x. So HBM expansion can shrink supply of ordinary DRAM.
- Micron gross margin is reported near 90% on phone and PC memory against 83% in the division selling HBM to Nvidia. Memory for consumers is currently the better business.
- Micron's $25B first US HBM packaging plant in New York adds no wafer capacity and lands in 2031. A $600M Wolfspeed partnership includes a $200M equity stake at a 20% premium. The 12-17 Apple-Micron $8.5B deal is the same US-supply thread.
- The Information (12-17): Alibaba, ByteDance and Tencent are trying to shrink multiyear memory purchase commitments with Samsung and SK Hynix, which is the first sign that US chip export rules reach memory demand.
- Nvidia reportedly proposes a Vera Rubin revenue share: Nvidia keeps ownership of the servers and takes the first about $5 per GPU hour, the neocloud keeps the next $3, and revenue above $8 is split. A drop in GPU price from $8 to $6 would cut the neocloud take about 70%. Unconfirmed, from a single analyst account.

## Why it matters

Ties to [memory hierarchy](memory-hierarchy.md) and [compute economics](compute-economics.md). Memory, not logic, is the binding constraint, and the revenue-share idea would move GPU price risk onto neoclouds. The China pullback is the counter-signal to "memory shortage through 2027".

## Research angle

Does KV-cache compression (the 4-bit NVFP4 cache work, [ScaleShift](../inference-efficiency/2026-12-18-scaleshift-nvfp4-kv-decode.md)) measurably soften HBM demand, or does Jevons-style demand absorb it? Track HBM bit-demand per token served.
