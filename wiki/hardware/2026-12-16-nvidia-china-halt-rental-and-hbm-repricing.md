# Nvidia pauses compliant China chips, plans rentals, and HBM gets repriced (2026-12-16)

**TL;DR.** Nvidia told Chinese customers it is pausing shipments of at least four chips that US rules still allow, including the L20, RTX Pro 5000 and RTX Pro 6000D ([The Information](https://www.theinformation.com/briefings/nvidia-halts-china-shipment-export-compliant-ai-chips)). Separately, its plan to rent instead of sell chips to some neoclouds could cut near-term revenue and raise depreciation. Memory pricing keeps tightening.

## Details

- **Rental plan:** under one scenario with a five-year rental period, The Information estimates Nvidia's October-quarter revenue would have grown 65% instead of the reported 103%. Under another scenario reported revenue would not change. The larger effect is on near-term cash ([The Information](https://www.theinformation.com/articles/nvidias-chip-rental-plan-reduce-near-term-revenue-raise-depreciation)).
- **Memory:** Morgan Stanley expects HBM prices to roughly double when customer contracts reset in early 2027, and notes HBM uses about 3x the wafer capacity of DDR5 per bit, which could squeeze conventional DRAM ([feed post](https://x.com/StockSavvyShay/status/2132942306345173043)). Wikimedia says its hardware bill tripled to $13M on higher memory, processor and storage prices ([AI Weekly Espresso](https://aiweekly.co), citing The Register).
- **Spare capacity:** Oracle resold a returned Microsoft GPU cluster at a 12% premium within 6.5 hours, per its co-CEO. Oracle also burned $24.4B of cash in the November quarter but says customers paying up front will slow the burn ([The Information](https://www.theinformation.com/briefings/oracle-burned-24-4-billion-november-quarter-says-trend-will-reverse)).
- **Allegation, unverified:** a Semafor report relayed by Ed Zitron says Nvidia shipped Amazon billions of dollars of GPUs months before they could be installed, with payment a year later ([post](https://x.com/edzitron/status/2132956731923648719)).
- **Photonics:** Broadcom invested $5M in Hyperlight, a photonic startup valued under $1B ([The Information](https://www.theinformation.com/articles/broadcom-invests-photonic-startup)).

## Relation to the wiki

- **Extends** [compute economics](compute-economics.md) and [the memory hierarchy](memory-hierarchy.md): HBM scarcity sets the price of every KV cache byte, which is why the cache-side work in [Async Attention and BCA](../inference-efficiency/2026-12-16-async-attention-bca-loopserve.md) has direct dollar value.
- Resolves nothing from the 12-14 "two-speed memory" prediction yet. Watch Micron's print.

Sources: [RSS](../../raw/rss/2026-12-15-the-information-nvidia-halts-china-shipment-of-export-compliant-ai-chip.md), [Gmail](../../raw/gmail/2026-12-15-newsletters.md).
