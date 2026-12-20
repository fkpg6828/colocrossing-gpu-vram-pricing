# ColoCrossing GPU server pricing: 8 plans from $275 to $495, which one is cheapest per GB of VRAM, and what do you pay on top? (full plan table inside)

ColoCrossing's GPU line runs **$275 to $495 per month**, and every one of the eight configurations ships on the same base server: 2 x Intel Xeon E5-2697v4, 256GB RAM, 2TB SSD, 1Gbps unmetered bandwidth and a /29 IPv4 block. It's a 1-month billing term, there's no setup fee, and the listed price is the renewal price. What changes between plans is only the GPU.

Below you'll find all eight GPU plans with exact prices, the cost per GB of VRAM (the number that actually separates a good deal from a bad one here), the annual spend for each, the full VPS, Cloud Metal and non-GPU dedicated server list, and the fees that sit outside the sticker price — including a $125/hour support charge that almost nobody mentions before signing up.

## Quick picks: three plans that make sense, and one that doesn't

> 👉 **[Check current ColoCrossing GPU server pricing](https://cloud.colocrossing.com/aff.php?aff=2350)**
>
> - **Single card, 24GB VRAM, tightest budget → Tesla K80 at $299/mo.** $24 more than the 12GB M40 for double the memory.
> - **Multi-GPU / 48GB total → 2 x Tesla K80 at $399/mo.** The cheapest VRAM per dollar in the entire lineup at roughly $8.3/GB.
> - **Skip the Quadro M2000 at $295/mo.** It's $4 cheaper than the K80 and gives you 4GB of VRAM instead of 24GB.

If you already know which card you want, the table below has the exact numbers. If you're still deciding whether a GPU box is the right purchase at all, the non-GPU section further down shows what $129.95 buys you without a graphics card.

## All 8 ColoCrossing GPU server plans

Every row below shares the same chassis: 2 x Intel Xeon E5-2697v4, 256GB RAM, 2TB SSD, 1Gbps unmetered, IPv4 /29, monthly billing.

| Plan | GPU / VRAM | Server spec | Price (USD/mo) | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| Tesla M40 | 1 x NVIDIA Tesla M40, 12GB DDR5, 3072 CUDA cores | 2x E5-2697v4 · 256GB · 2TB SSD | $275 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Quadro M2000 | 1 x NVIDIA Quadro M2000, 4GB DDR5 | 2x E5-2697v4 · 256GB · 2TB SSD | $295 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Tesla K80 | 1 x NVIDIA Tesla K80, 24GB DDR5 | 2x E5-2697v4 · 256GB · 2TB SSD | $299 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Quadro M4000 | 1 x NVIDIA Quadro M4000, 8GB DDR5 | 2x E5-2697v4 · 256GB · 2TB SSD | $325 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Tesla M40 | 2 x NVIDIA Tesla M40, 12GB each (24GB total) | 2x E5-2697v4 · 256GB · 2TB SSD | $375 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Tesla K80 | 2 x NVIDIA Tesla K80, 24GB each (48GB total) | 2x E5-2697v4 · 256GB · 2TB SSD | $399 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Radeon Pro WX 9100 | 1 x AMD Radeon Pro WX 9100, 16GB DDR5 | 2x E5-2697v4 · 256GB · 2TB SSD | $425 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Tesla M10 | 1 x NVIDIA Tesla M10, 32GB DDR5 | 2x E5-2697v4 · 256GB · 2TB SSD | $495 | 1 month, no setup fee | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Two things about that table are worth flagging. First, every button on the GPU page reads "CONTACT TO ORDER" rather than a checkout link, so these are sales-assisted orders, not instant self-serve provisioning. Second, the $425 Radeon Pro WX 9100 and the $495 Tesla M10 show up on ColoCrossing's own GPU page but not in the two third-party directories that track the brand, which list six GPU plans each. That's a directory coverage gap, not proof the plans are gone — confirm availability with sales before you budget around either one.

## Cost per GB of VRAM: where the real gap is

Sticker price tells you what you pay. Price divided by VRAM tells you what you get. All figures below are the monthly price times twelve for the annual column, with no setup fee added because none is charged.

| Plan | VRAM | Price/mo | $/GB VRAM/mo | Annual (×12) |
| --- | --- | --- | --- | --- |
| 2 x Tesla K80 | 48GB | $399 | ~$8.3 | $4,788 |
| Tesla K80 | 24GB | $299 | ~$12.5 | $3,588 |
| Tesla M10 | 32GB | $495 | ~$15.5 | $5,940 |
| 2 x Tesla M40 | 24GB | $375 | ~$15.6 | $4,500 |
| Tesla M40 | 12GB | $275 | ~$22.9 | $3,300 |
| Radeon Pro WX 9100 | 16GB | $425 | ~$26.6 | $5,100 |
| Quadro M4000 | 8GB | $325 | ~$40.6 | $3,900 |
| Quadro M2000 | 4GB | $295 | ~$73.8 | $3,540 |

The K80 versus M40 comparison is the one that matters for most buyers. A $24 monthly difference separates a 12GB card from a 24GB card, and the per-GB cost nearly halves in the process. Over a year that's $288 more for twice the memory.

The Quadro cards sit at the other end. The M2000 at $295 costs $73.8 per GB of VRAM — roughly six times the K80's rate — for 4GB. The M4000 at $325 isn't much better at $40.6/GB. Unless you specifically need a workstation-class card for display output or a particular driver stack, neither makes financial sense next to the K80.

The two M40s are a different calculation. Two 12GB cards at $375 give you the same 24GB total as a single K80 for $76 more per month. Whether that's worth it depends on whether your workload can use two devices in parallel; if it can't, you're paying a premium for memory you can't pool.

## The rest of the catalog: VPS, Cloud Metal and non-GPU dedicated servers

The GPU boxes are the top of the range. ColoCrossing also sells cheap virtual servers and plain metal, and for a lot of readers those are the honest answer.

### Cloud VPS and Cloud Metal

All VPS plans include 1 IPv4 and 20,000GB monthly traffic, hosted in Buffalo. Annual pricing is the monthly rate times twelve, with no discount for paying upfront.

| Plan | vCPU / RAM | Storage | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- |
| Cloud VPS 1GB | 1 core / 1GB | 25GB SSD | $3.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud VPS 2GB | 2 cores / 2GB | 50GB SSD | $6.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud VPS 4GB | 3 cores / 4GB | 100GB SSD | $13.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud VPS 8GB | 4 cores / 8GB | 165GB SSD | $24.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud VPS 12GB | 6 cores / 12GB | 200GB SSD | $39.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud VPS 16GB | 8 cores / 16GB | 330GB SSD | $45.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud Metal 8GB | 4 cores / 8GB | 120GB SSD | $20.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud Metal 16GB | 8 cores / 16GB | 250GB SSD | $38.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud Metal 32GB | 8 cores / 32GB | 500GB SSD | $78.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

### Non-GPU dedicated servers

Fourteen configurations are listed without a GPU. The E3-1240v3 at $34.95 and the dual E5-2683v4 with 128GB at $129.95 are the two that come up most often in comparisons, and the second one is relevant later in this article.

| Plan | Cores | RAM | Storage | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- | --- |
| Intel Xeon E3-1240v3 | 4 | 32GB | 1000GB SSD | $34.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1270v6 | 4 | 32GB | 1000GB SSD | $59.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1270v6 | 4 | 64GB | 1000GB SSD | $79.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon E5-2683v4 | 32 | 128GB | 1000GB SSD | $129.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon E5-2683v4 | 32 | 256GB | 1000GB SSD | $149.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon E5-2699v4 | 44 | 128GB | 1000GB SSD | $169.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| AMD Ryzen 9 3900X | 12 | 128GB | 1000GB NVMe | $179.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon E5-2699v4 | 44 | 256GB | 1000GB SSD | $189.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon Gold 6152 | 44 | 256GB | 3.8TB NVMe | $199.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| AMD Ryzen 9 5950X | 16 | 128GB | 1000GB NVMe | $209.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon Platinum 8180 | 56 | 256GB | 3.8TB NVMe | $249.95 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x AMD EPYC 7551 | 64 | 128GB | 1000GB NVMe | $269.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x AMD EPYC 7551 | 64 | 256GB | 1000GB NVMe | $299.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| AMD EPYC ROME 7402P | 24 | 256GB | 3.8TB NVMe | $379.00 | [View plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Different directories count ColoCrossing's catalog differently — one lists 29 plans, another 37, and the plan-level lists don't fully overlap. Treat the official pages as the source of truth and the counts as an artifact of when each directory last crawled.

## What sits outside the $275 sticker price

This is the part that changes the math, and it's all in ColoCrossing's own terms rather than on the pricing page.

- **Support is billed at $125/hour, in 15-minute increments.** Every support request is billable. There is no free ticket tier in the published terms. A single hour of back-and-forth costs nearly half a month of the cheapest dedicated server.
- **Backups cost extra.** ColoSafe is $25/mo for one endpoint including 1TB, +$10 per additional endpoint, +$25 per additional terabyte. A K80 with backups is $324/mo, or $3,888 a year instead of $3,588.
- **Extra IPv4 addresses are $2 per IP per month**, requested by ticket. You get a /29 block included, which is five usable addresses.
- **No money-back guarantee is published.** The terms provide a pro-rated return of unused fees only if ColoCrossing cancels the service, not if you do.
- **Cancellation must go through the billing center at least six days before the invoice due date.** Miss it and the next cycle bills.
- **Auto-renewal is on by default.**
- **Data recovery attempts are billed at the hourly sysadmin rate**, and rented hardware carries only the manufacturer's or distributor's parts warranty.
- **Standard servers are provisioned within 24 hours.**
- **IRC and shell servers are not permitted.** Excessive resource use can trigger CPU process limits or a bandwidth throttle, with the customer contacted first where possible.

The support charge deserves its own sentence. If you're comfortable managing a server yourself and expect zero tickets, it never applies. If you're renting your first dedicated box and expect to lean on the provider for setup help, budget for it.

> 👉 **[See the full plan list and contract terms before you order](https://cloud.colocrossing.com/aff.php?aff=2350)**

## Who shouldn't buy these, and what to confirm first

Three honest caveats.

**These are older GPU models.** The lineup is Tesla M40, K80, M10, Quadro M2000, M4000 and Radeon Pro WX 9100. ColoCrossing publishes VRAM sizes and, for the M40, CUDA core counts (3072). It publishes no compute figures, no memory bandwidth and no benchmarks. If your workload depends on a specific generation or instruction set, check compatibility with the card before ordering — the spec sheet won't tell you.

**Nobody has reviewed this provider on the directories that track it.** One directory shows a 0.0/5 average next to a note that there are no customer reviews yet. That's an empty score, not a bad one. There's no independent performance data on these GPU boxes to lean on, so your own testing is the only measurement you'll get.

**Orders are sales-assisted.** "CONTACT TO ORDER" means you'll talk to someone before provisioning. Use that conversation to confirm the exact card, the data center, and whether the two plans that only appear on the official page (WX 9100 at $425, M10 at $495) are currently available.

You should also skip the GPU line entirely if what you actually need is RAM and cores. A 2 x E5-2683v4 with 128GB is $129.95/mo, less than half the cheapest GPU plan, and a 256GB version is $149.95. If there's no CUDA or rendering work in your future, that's the better buy.

## FAQ

**Will the renewal price go up?**
Third-party tracking records the renewal price as identical to the intro price across all 29 plans it follows, and the K80 plan page shows one billing term — 1 month at $299.00 — with no discount and no setup fee, unchanged since tracking began in October. The official GPU page shows monthly prices only, with no annual prepay discount.

**Can I get a refund if I change my mind?**
No refund window is published. The terms provide a pro-rated return of unused fees only when ColoCrossing cancels the service. Cancel through the billing center at least six days before your invoice due date, and remember auto-renewal is on by default.

**Is there a cheaper way to start?**
Yes. Cloud VPS starts at $3.95/mo for 1GB RAM and Cloud Metal at $20/mo for 8GB. Neither has a GPU, but either is a reasonable way to test the network and support before committing $299 a month. One third-party directory lists a 25%-off code for VPS and Cloud Metal, but it isn't confirmed on ColoCrossing's own site — don't build a budget around it.

**Can I choose the data center?**
ColoCrossing operates 10 locations: Buffalo, New York City, Chicago, Dallas, Los Angeles, Atlanta, Seattle and San Jose in the US, plus Toronto and Dublin. Availability varies by plan, so confirm your preferred location when you order.

## Which one to pick

- **12GB of VRAM is enough** → Tesla M40, $275/mo, $3,300 a year.
- **You need 24GB on one card** → Tesla K80, $299/mo. The $24 premium over the M40 buys double the memory.
- **Your workload splits across devices** → 2 x Tesla K80, $399/mo, 48GB total at about $8.3/GB. The best VRAM-per-dollar in the lineup.
- **You want a single 32GB card** → Tesla M10, $495/mo. Confirm availability first; third-party directories don't list it.
- **No GPU work at all** → 2 x E5-2683v4 with 128GB at $129.95/mo, or 256GB at $149.95.

Before you order, confirm two things: that the specific card and data center you want are in stock, and whether you're adding ColoSafe backups at $25/mo — because $299 and $324 are different budgets over twelve months.

> 👉 **[Start with the ColoCrossing GPU plan that fits your budget](https://cloud.colocrossing.com/aff.php?aff=2350)**
