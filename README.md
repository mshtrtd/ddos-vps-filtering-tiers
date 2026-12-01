# DDoS Protected VPS Cheap: What $2–$5 a Month Really Filters, Which Slice Fits Your Workload, and the $3 Add-On That Changes the Math (Full Plan Table)

A budget of $3 to $8 a month buys upstream filtering of volumetric floods at layers 3 and 4. It rarely buys application-layer protection, and on most cheap plans nobody will rate-limit an HTTP flood for you.

BuyVM, the consumer brand of FranTech Solutions, is unusual in this price band because it sells DDoS filtering as a priced line item rather than a badge on the homepage: **$3 per month per protected IPv4**, added to a KVM slice that starts at $2 per month with unmetered 1 Gbps bandwidth. The real entry price for a protected box is therefore about $5, not $2, and you can see exactly what that money buys.

Below: the full plan list, what "DDoS protected" means at this price across several providers, the three variables that make a starting price look cheaper than it is, and pick-by-workload rules so you can order once.

> **Most readers should start here:** Slice 1024 (1 GB RAM, 20 GB SSD, unmetered 1 Gbps) plus the $3/mo DDoS-protected IP, about $6.50/mo at list prices. It is the smallest slice with enough RAM to run a game server, a reverse proxy, or a few small sites without swapping. On the tightest budget, Slice 512 plus protection comes to roughly $5/mo.
> 👉 [Check current Slice pricing and stock](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM's full plan list

All seven KVM slices share the same network shape: unmetered bandwidth on a 1 Gbps port, one IPv4, and a /48 IPv6 block. The CPU column is where the lineup splits. The first three slices run on fair-share cores; from Slice 4096 upward you get dedicated cores that don't compete with neighbours.

| Plan | CPU / RAM / Disk | Bandwidth & port | Price (monthly) | Order |
| --- | --- | --- | --- | --- |
| Slice 512 | 1 core (fair share) / 512 MB / 10 GB SSD | Unmetered, 1 Gbps | $2.00/mo ($24/yr) | [ Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 core (fair share) / 1 GB / 20 GB SSD | Unmetered, 1 Gbps | $3.50/mo | [ Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 core (fair share) / 2 GB / 40 GB SSD | Unmetered, 1 Gbps | $7.00/mo | [ Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 1 dedicated core / 4 GB / 80 GB SSD | Unmetered, 1 Gbps | $15.00/mo | [ Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 8GB | 2 dedicated cores / 8 GB / 160 GB SSD | Unmetered, 1 Gbps | $30.00/mo | [ Order High-Vol 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 12GB | 3 dedicated cores / 12 GB / 240 GB SSD | Unmetered, 1 Gbps | $45.00/mo | [ Order High-Vol 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 16GB | 4 dedicated cores / 16 GB / 320 GB SSD | Unmetered, 1 Gbps | $60.00/mo | [ Order High-Vol 16GB](https://my.frantech.ca/aff.php?aff=7343) |

Two things about these numbers. The $15/mo price for the 4 GB dedicated-core slice is confirmed on BuyVM's own KVM slices page, which also compares it against DigitalOcean, Linode and Vultr at the same RAM figure. The smaller slices carry legacy list prices and are the ones that go out of stock; a review tracking the provider on 23 October 2026 recorded the live cart listing a Ryzen KVM line at **$3.00/mo for 512 MB and $5.00/mo for 1 GB**. Check the cart price before you commit, and don't plan a project around a slice that shows sold out.

Memory and core count are not the only dials. These are the priced add-ons that matter for an attack-facing box:

| Add-on | Price | Note |
| --- | --- | --- |
| DDoS-protected IP | $3.00/mo per IP | All locations, added to any KVM slice |
| Anycast IP with DDoS protection | $5.00/mo | Needs an active Anycast IP; scrubbing runs through Cloudflare Magic Transit |
| DDoS-protected BGP session | $50.00/mo | Requires your own IP addresses plus a KVM slice |
| Additional IPv4 | $2.00/mo | All locations |
| Block storage slab, 256 GB | $1.25/mo | Moves between services in the same facility without a reboot |
| Nightly backups | 10% of plan price | $0.50/mo on the 512 MB and 1 GB slices |
| Offloaded SQL | $1.00/mo | Las Vegas and New York, KVM only |

## What "DDoS protected" actually covers on a cheap VPS

The phrase covers at least three different products, and the price gap between them is the whole story.

Cloudzy is the most explicit. Mitigation is included on every plan from $2.48/mo with no add-on, and the FAQ names the scope: UDP floods, SYN floods, ICMP floods, DNS amplification, NTP reflection, described as **layer 3/4 attacks**. Application-layer attacks "require additional tools like rate limiting or WAF, which you configure on your server." It still gives you root, iptables and fail2ban to do that with, but the filtering itself stops at the network layer.

Rad Web Hosting shows the same split through its pricing table. Every DDOS-SSD plan card claims 1 Tbps and up to 1.4 billion pps, while the feature comparison on that page lists **Standard protection at "Up to 5 Gbps"** and reserves "Up to 1+ Tbps", advanced WAF, AI filtering and custom traffic rules for Premium. Both figures sit on one page, so the tier you buy determines which one applies.

Liquid Web puts a hard price on the ladder, and it is the clearest illustration in this batch. On its page dated 6 February 2025: Standard is free and covers volumetric floods **up to 2 Gbps**; Advanced costs **$99/mo per server** and goes to 10 Gbps; Premium costs **$499/mo per account** for complete layer 4 protection against complex or sustained attacks. Those figures are as shown on that page and may have changed since.

Read together, the rule for a cheap DDoS protected VPS is simple. Base price buys you absorption of big dumb floods upstream, which handles the attacks most people actually receive. It does not buy you a WAF, and it does not buy you someone tuning thresholds when the traffic looks legitimate. For BuyVM specifically, the public wiki prices the protection add-on and links to a separate DDoS page without publishing a mitigation capacity in the plan documentation, so ask support for the number in writing and keep the reply.
👉 [Open the slice order page and add a protected IP](https://my.frantech.ca/aff.php?aff=7343)

## Three things that make a starting price look lower than it is

**Contract length.** Rad's DDOS-SSD-1 is $39.99/mo on a monthly term and $15.96/mo on a 36-month term, a 2.5x difference for identical hardware (1 vCPU, 1 GB RAM, 16 GB RAID10, 1 TB transfer). The asterisk does a lot of work in that table. If you might move in a year, the cheap column is not available to you.

**Promotional pricing.** Cloudzy's $2.48 is $4.95 cut by 50%, and the page does not state when the promotion ends or what the plan renews at. The 14-day money-back guarantee is the hedge, but you should assume the long-run price is the crossed-out one until the provider says otherwise.

**Billing granularity.** LightNode bills hourly, which is useful for a specific job: keep a small slice running normally, and when you expect a stress window or a launch, scale up for a few hours and drop back. The same trick applies to any provider that bills by the hour, and it is how you avoid paying production prices for a test.

BuyVM's version of this problem is different, and it is the one people miss. The $2 headline is the slice. Protection is $3 more, so the comparable figure against Cloudzy's $2.48 or AvenaCloud's €5.50 is $5.00. That is still cheap for unmetered 1 Gbps with a filtered IP, but compare the right number.
👉 [See what the 1 GB and 4 GB slices cost today](https://my.frantech.ca/aff.php?aff=7343)

## Picking a slice by workload

**Minecraft or another Java game server.** Memory is the binding constraint, not bandwidth. A vanilla survival server for a few friends will not run in 512 MB. Start at Slice 1024, move to Slice 4096 when you add mods or a dozen regular players, since that is also where the CPU stops being fair-share. The $3 protected IP matters more here than anywhere else on this list, because game servers attract volumetric floods as a hobby.

**Small store or WordPress site.** Slice 1024 handles a low-traffic store. Put Cloudflare in front as well, then use the origin firewall for the layer 7 noise that upstream filtering can't see.

**API or reverse proxy.** 512 MB runs nginx comfortably. This is the one case where the $2 slice plus $3 protection, about $5/mo, is genuinely the right buy.

**Authoritative DNS or mail.** RAM is trivial, reachability is everything, so a protected IP is close to mandatory. Two catch points: outbound mail is opt-in (port 25 needs a ticket, and unsolicited email gets accounts terminated), and a second IPv4 costs $2/mo if you want to separate mail from web traffic.

**You got hit once and want to stop thinking about it.** Cheapest slice plus protected IP, Cloudflare's free tier in front, fail2ban on the box. That combination costs less than a sandwich per week and covers the common cases.

## Where BuyVM sits against other cheap DDoS protected VPS pricing

| Provider | Entry price | What's in it | Protection scope as published |
| --- | --- | --- | --- |
| Cloudzy | $2.48/mo (50% off $4.95) | 512 MB, 1 vCPU, 20 GB NVMe, 1 TB on 40 Gbps | L3/L4 included on all plans; L7 on you |
| BuyVM | $2.00/mo + $3.00/mo per protected IP | 512 MB, 1 core, 10 GB SSD, unmetered 1 Gbps | Add-on priced per IP; capacity not stated in plan docs |
| AvenaCloud | €5.50/mo | 1 core, 1 GB, 10 GB SSD, unlimited traffic | Claims volumetric, protocol and application-layer cover; no capacity or port speed published |
| LightNode | $7.71/mo | 1 vCPU, 2 GB, 50 GB NVMe, 1 TB | "Real-time detection and mitigation"; no Gbps or layer detail published |
| Rad Web Hosting | $15.96/mo at 36 months ($39.99 monthly) | 1 vCPU, 1 GB, 16 GB RAID10, 1 TB | Card says 1 Tbps; feature table says 5 Gbps on Standard |
| Liquid Web | $17/mo (page dated Feb 2025) | 1 vCPU, 4 GB, 120 GB, 2 TB | Free tier up to 2 Gbps; $99/mo to 10 Gbps; $499/mo full L4 |

The pattern: the cheapest few dollars buy layer 3/4 absorption and nothing else, and only two providers in that table publish a number you can hold them to. BuyVM's edge is the unmetered 1 Gbps port and the fact that the protection line item is visible instead of buried. Its weakness is stock on the small slices and a three-day money-back window, as recorded in the October 2026 review tracking it, against Cloudzy's 14 days. Test on day one.

## Before you order

- Confirm the mitigation capacity for the protected IP in a ticket. The wiki prices the add-on at $3/mo and links onward without a number in the plan docs.
- Check whether the slice you want is in stock. The 512 MB and 1 GB tiers are the ones that disappear.
- Budget the add-ons you actually need: backups are 10% of plan price, a second IPv4 is $2/mo, block storage is $1.25/mo per 256 GB.
- Note that no uptime SLA is published, and Trustpilot sits at 3.8/5 across 948 reviews.
- Payment runs through card, PayPal, crypto and Alipay, so a card-only checkout is not a blocker.
- If you need Windows, templates are offered at no licence charge on 1 GB and larger slices, though the OS list on the marketing page still names Server 2008 R2 and 2012 R2, which suggests that copy hasn't been refreshed.

Which one to buy, in one line each: 512 MB plus a protected IP if you run a proxy or DNS and nothing else. Slice 1024 plus protection as the default for a small game server or a couple of sites. Slice 4096 once you want a dedicated core and 4 GB. Anything above that is for resellers and multi-service boxes, and at that point you are no longer shopping in the cheap tier.

👉 [Start with Slice 1024 and a $3 protected IP](https://my.frantech.ca/aff.php?aff=7343)
