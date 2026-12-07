# VMRack review: is the $13 Premium plan really CN2 GIA, and can you get your money back? (three bandwidth classes, SLA exclusions, refund terms)

VMRack sells three bandwidth classes on one pricing page, and only one of them carries the CN2 GIA, AS9929 and CMIN2 routes the marketing leads with. That one is Premium, sold under L3 plan codes, and the cheapest Premium box in the current list runs $9.99/mo for 2 vCPU, 2 GB RAM and 20 GB NVMe. The middle class, Platinum or L2, is labelled 163/10099/CMI and was measured in September 2026 returning over Unicom 4837 no matter which carrier was probed. Global BGP, or L1, has no China optimisation at all.

Everything else here is about the parts the sales page skips: a $40/hour charge for filing a payment dispute, an SLA that excludes DDoS by name, a 3-day window for claiming credits, a billing change that cut metered traffic in half mid-contract, and a "founded 2014" line sitting next to a domain registered in June 2025.

> **The short version.** Buy Premium (L3) or buy something else. L3.VPS.2C2G.Base at $13.99/mo (2 vCPU / 2 GB / 40 GB) is the configuration most people comparing "VMRack CN2 GIA" have in mind; L3.VPS.2C4G.Base at $19.99/mo doubles RAM to 4 GB. Test the return route with traceroute inside the first three days, because after that the money is gone in cash terms. Anyone serving US or EU users only should take a Global BGP plan at $5.66–$9.66/mo and skip the China premium entirely.
>
> 👉 [See the current Premium (L3) plan list and stock](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)

## All VMRack VPS plans, current prices

The table below reflects VMRack's own plan data as tracked on 24 November 2026. Every entry is a monthly term at the price shown, renewing at the same rate, with root access on KVM. The configurator prices CPU, RAM, disk, traffic and IPs separately, so a custom build can land between two list rows.

| Plan | Class / location | vCPU / RAM / NVMe | Price | Order |
| --- | --- | --- | --- | --- |
| L1.VPS.2C4G.Base | Global BGP, LAX-DC1 | 2 / 4 GB / 60 GB | $5.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Base | Global BGP, LAX-DC2 | 2 / 2 GB / 20 GB | $6.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Base | Platinum, LAX-DC2 | 2 / 2 GB / 30 GB | $7.88/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.VPS.2C4G.Base | Platinum, LAX-DC1 | 2 / 4 GB / 60 GB | $8.88/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L1.VPS.4C4G.Plus | Global BGP, LAX-DC1 | 4 / 4 GB / 80 GB | $9.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Base | Premium, LAX-DC2 | 2 / 2 GB / 20 GB | $9.99/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Plus | Global BGP, LAX-DC2 | 2 / 2 GB / 30 GB | $12.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.VPS.4C4G.Plus | Platinum, LAX-DC1 | 4 / 4 GB / 80 GB | $12.88/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Plus | Platinum, LAX-DC2 | 2 / 2 GB / 30 GB | $12.88/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.VPS.2C2G.Base | Premium, LAX-DC1 | 2 / 2 GB / 40 GB | $13.99/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L1.VPS.4C8G.Plus | Global BGP, LAX-DC1 | 4 / 8 GB / 100 GB | $16.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.VPS.2C4G.Base | Premium, LAX-DC1 | 2 / 4 GB / 60 GB | $19.99/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L2.VPS.4C8G.Plus | Platinum, LAX-DC1 | 4 / 8 GB / 100 GB | $20.88/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Plus | Premium, LAX-DC2 | 2 / 2 GB / 30 GB | $23.99/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C4G.Pro | Global BGP, LAX-DC2 | 2 / 4 GB / 40 GB | $25.66/mo | [Order](https://vmrack.net/pricing?ref_code=5whBVvrNuhh) |

Two products sit outside that list. An unmetered Premium plan, L3.BVPS.DC1.2C2G.Base, gives 2 vCPU / 2 GB / 20 GB with unlimited traffic on a fixed 50 Mbps port at $286.00/mo. Bare metal uses the same three bandwidth classes and starts at $860.00.

Advertised entry prices for VMRack vary wildly because the configurator rebuilds the quote every time you change an option: one reviewer watched the entry selection move from $11.50 to $6.50 between two reads minutes apart. Aggregator sites quoting $9.99 or $5.99 are describing different classes, not different deals on the same box.

## Three bandwidth classes, one of them real

VMRack's pricing page lists the bandwidth types in a dropdown: Premium (CN2/9929/CMIN2 return routes), Platinum (163/10099/CMI, "return via 10099"), and Global BGP (Cogent/Arelion). The plan codes follow the same ladder. L3 is Premium, L2 is Platinum, L1 is Global BGP.

An independent review published on 27 September 2026 ran return traceroutes on the Platinum class and got Unicom 4837 whichever of the three Chinese carriers it tested. That doesn't make Platinum useless. It makes it an ordinary China-facing route wearing a premium label, priced between the other two tiers at $7.88–$12.88. The same reviewer summarised the range as: only L3 is worth buying, L1 and L2 exist to park traffic, and L1's direct connection is a struggle.

Read the plan code before you read the banner. If it starts with L1 or L2, the CN2 GIA sentence at the top of the page doesn't apply to what you're buying.

## Hardware: solid CPU, ordinary disk, and two different processors

Two published benchmark sets disagree about the CPU, and the disagreement is genuine. Geekbench 5 single-core came out at 1245 on a Premium machine identified as AMD EPYC-Rome, and 1011 single / 1957 multi on a US-native machine, a 1011–1308 spread across the two tests. A separate review on 28 October 2026 built a custom 2C2G box and found an Intel Xeon Skylake (IBRS) at roughly 2.49 GHz under KVM. Different classes, different nodes, different silicon. Don't merge the numbers into one "VMRack performance" figure.

That October test is the more detailed of the two. On a 2C2G build: 1.93 GB usable RAM, 19.49 GB disk, no swap, IPv6 not enabled, sysbench single-core 688.60 and multi-core 1345.70, fio 4K random read and write both around 25.5k IOPS at roughly 102 MB/s per direction, 64K around 9,100 IOPS each way, Stream memory bandwidth 9.46–11.72 GB/s. The reviewer flagged that the server was about five hours old with a load average of 0.00, so those are fresh-provision numbers and say nothing about month three.

A Zhihu hands-on of L3.VPS.2C2G.Base recorded 2 cores, 2 GB RAM, 40 GB disk, a 500 Mbps port and 1,500 GB monthly traffic, with UnixBench around 2,600 on two cores. Low-end plans show similar disk behaviour: a 1C1G test measured about 339 MB/s on NVMe.

The pattern across all of these is a CPU that benchmarks well for the price and storage and international throughput that don't stand out.

## Network: the return routes are real, the speed isn't uniform

The traceroute evidence is the strongest part of the product. On the October test, Telecom traffic returned over CN2-BackBone, Unicom over AS9929 / CNC-BACKBONE, and Mobile over CMIN2-NET. That is the combination VMRack advertises, on the class that advertises it.

The same test measured latency of roughly 267–350 ms and downloads of 5–165 Mbps from the three carriers' nearby test points. Both numbers come from a single session and shouldn't be treated as a national average, but they make the point that a premium return path doesn't guarantee throughput at your ISP's peering point.

VMRack's own article claims packet loss held strictly under 1% during the 20:00–23:00 peak, with Telecom bypassing 163 congestion via CN2 GIA, Unicom steady on AS9929 and Mobile on CMIN2. That's the vendor testing its own network; treat it as a design goal rather than a measurement.

One review site (TokDou, updated 30 September 2026) reports 150–170 ms Los Angeles to Shanghai with 300–500 Mbps off-peak, then labels the routing "standard, not China-optimized." That contradicts every traceroute on the Premium class. The same page carries a referral code and answers FAQ questions about Vultr and RackNerd, so its network section is worth discounting.

## IP and streaming: what unlocks and what doesn't

The IPs are native US, and the October test found a long list of services reporting US region natively: Netflix (including its own CDN node in LAX), Disney+, Amazon Prime Video, YouTube, TikTok, Spotify registration, ChatGPT, Gemini, Google Play, Paramount+, and a working Apple region check. Two services failed: Claude and Perplexity AI both came back banned, Wikipedia editing was blocked, and Instagram licensed audio was rate-limited rather than unlocked.

VMRack's own article claims a very low Scamalytics fraud score placing the range in a clean commercial bracket. A low-end plan review classified the address as an IDC IP with low risk, with a few databases reading it as a commercial/residential hybrid.

The offer terms are explicit that IPs are not guaranteed to unlock streaming services, which matters more than any single test result: a range can be clean today and flagged next month, and that isn't a service failure under the contract.

## Refunds, the $40/hour dispute fee, and the 3-day clock

This is where the paperwork stops being boring.

The terms of service state that all payments received are non-refundable, that refunds are issued only as a non-withdrawable account balance, and that "poor network quality" and "suffering a DDoS attack" are explicit exclusions. A separate published refund policy tracked in November 2026 is slightly more generous on paper: a 7-day window for new orders only, full credit within 3 days if you've used no more than 10 GB of transfer, partial credit up to day 7 calculated on remaining time or remaining transfer (whichever is lower), payment-gateway fees deducted, and a cap of three refunds per product series. Credit, not cash, in every case.

Dispute a payment with your bank and the account closes. VMRack bills the handling at $40 per hour in 15-minute increments, and service stays offline until that's paid.

The SLA commits to 99% uptime with a credit table: half a month below 99%, a full month below 95%, two months below 90%. Claims must be filed within 3 days with logs or monitoring evidence, or they're treated as waived. The exclusion list is longer than the commitment. It covers scheduled and emergency maintenance, your own software, configuration or data, resource-limit enforcement and fair-use throttling, security events including a DDoS against your VPS and the vendor's own mitigation response (traffic scrubbing, rate limiting, null-routing, blackholing), upstream and third-party failures including an IP blocked by a government, regulator or third party, and arrears. The text states plainly that DDoS filtering is not part of an SLA plan.

That last line is worth holding against the review sites that list "DDoS protection included on all plans" as a feature. The SLA says otherwise.

👉 [Start on a monthly Premium plan and test the route before committing](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)

## The billing change that halved metered traffic

VMRack shipped bidirectional billing to production without fully testing it. Uploads started counting against the traffic allowance, which meant every existing plan's usable monthly volume was effectively cut in half mid-contract, with no plan change and no price change.

The company's response was public: traffic doubled on affected plans, another 30% added in December, coupons issued, existing plans allowed to renew on their original terms, and an apology posted under the company's own name. Renewal pricing can still change with at least 30 days' notice, effective from the next renewal.

Two things follow. A traffic figure on a VMRack plan is a number the vendor can change inside the contract term, and this vendor has already done it once. And the recovery was handled in the open rather than quietly, which is not nothing in this market.

## Who is actually behind VMRack

The site footer credits EASY LINK, LLC, and test IPs sit in AS46783 EASY LINK LLC in Los Angeles. VMRack describes itself as EasyLink's in-house cloud infrastructure arm, running a self-built Los Angeles data centre with 2N redundant UPS, precision ventilation, VESDA smoke detection, gas fire suppression, 7×24 access control and CCTV, and on-site engineers.

The timeline is less tidy. The site says the company was founded in Los Angeles in 2014. The vmrack.net domain was registered on 30 June 2025, and nothing on the site explains the eleven-year gap. The claims of 30,000+ customers and 150,000+ active servers have no independent corroboration anywhere I could find.

Support is another gap: marketing copy mentions phone, email and chat, but the contact page is a sales form with no published phone number or support address.

## Who should buy VMRack, and who shouldn't

Buy Premium if you need China return routing and you're comfortable that the money doesn't come back as cash. The triple-carrier return path is verified by third-party traceroute, the CPU benchmarks well for the price, and the plan codes make it possible to buy the right tier deliberately.

Don't buy Premium if your users are in North America or Europe. Global BGP L1 gives you 2 vCPU / 4 GB / 60 GB at $5.66/mo, the same hardware lineage without China routing. Don't buy Platinum expecting AS9929 either.

For reference, here's what the alternatives cost, all verified:

- **DMIT**: CN2 GIA entry at $10.90/mo, a published 99% SLA with a credit table, 3-day full and 30-day partial refunds, and a written IP replacement policy. If a usable refund matters, this is the comparison that hurts VMRack.
- **VMISS**: CN2 GIA, AS9929 and CMIN2 on a single box from CAD 5.00/mo. The closest thing to a like-for-like on routes at a lower monthly commitment.
- **LightLayer**: 100–200 Mbps unmetered on its Global class at $24.99/year, for bandwidth per dollar rather than route quality.
- **RackNerd** at $21.99/year and **HostDare** at $19.49/year on promo: the cheap annual tier, no China optimisation.
- **BandwagonHost**: the long-standing pick for China-route buyers, and more expensive. VMRack is a lower-cost candidate against it, not a full replacement.

## Picking a plan

Match the class to where your users are, then the size to what you're running:

- China Telecom, Unicom or Mobile users in the mix, latency matters → Premium L3, starting at L3.VPS.DC2.2C2G.Base $9.99/mo or L3.VPS.2C2G.Base $13.99/mo for the larger disk.
- US or EU audience, no China routing needed → Global BGP L1, L1.VPS.2C4G.Base at $5.66/mo.
- You want the middle price but can't name a reason → you're buying the label, not the route. Skip it.
- More than 4 GB RAM with China routing → L3.VPS.2C4G.Base at $19.99/mo, or bare metal from $860 if you've outgrown VPS limits.

Two things to confirm before checkout: that the plan code starts with L3 if you're paying for CN2 GIA, and that the term you pick is monthly for the first cycle, since the refund path only returns account credit within a 7-day window and only on new orders.

👉 [Open VMRack's pricing page and check the plan code before you pay](https://vmrack.net/pricing?ref_code=5whBVvrNuhh)
