# Best Web3 Analytics Platforms: Which Type Do You Actually Need, What Does the Free Tier Really Include, and What Will Year Two Cost?

Sort the market by the question you need answered, then compare vendors inside that category. A growth team tracing ad spend to wallet conversions needs a different product from an analyst writing SQL against raw chain data, and the two rarely live in the same tool. Verified entry prices sketch the range: Dune Analyst at $75/month ($65 on annual billing), Nansen Pro at $49/month billed annually, DeFiLlama Pro at $49/month, and Addressable at $2,000/month for paid wallet acquisition.

> **Quick pick:** If you want web traffic, wallet connects and attributed onchain value in one dashboard without assembling a data stack, MintFunnel Analytics is built for exactly that job. Free covers 1,000 tracked events a month, Starter runs $99/month with a 14-day trial, Pro $299/month, Scale $999/month. [👉 See the current MintFunnel Analytics plans](https://mintfunnel.co/pricing?ref=6GTQSBJV)

## MintFunnel Analytics: all four plans, priced

Four self-serve tiers, metered by tracked events and connected data sources.

| Plan | Core configuration | Price | Billing and trial | Sign up |
| --- | --- | --- | --- | --- |
| Free | 1,000 tracked events/mo; 1 data source; web analytics plus onchain attribution; CAPI push-back to Google, Meta, X and TikTok; onchain events and no-code goals | $0 | Monthly; no card, ad campaign or press release needed | [ Start on the free plan](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| Starter | 10,000 events/mo; 5 data sources; everything in Free; optional source and event add-ons | $99/mo, or $950/yr | 14-day free trial | [ Open Starter](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| Pro | 50,000 events/mo; 10 data sources; everything in Starter plus webhooks and priority support (1 business day) | $299/mo | 14-day free trial | [ Open Pro](https://mintfunnel.co/pricing?ref=6GTQSBJV) |
| Scale | 250,000 events/mo; 25 data sources; everything in Pro plus full-account CSV export, custom contract tracking and priority support (4 business hours) | $999/mo | Starts paid immediately, no trial | [ Open Scale](https://mintfunnel.co/pricing?ref=6GTQSBJV) |

Three details sit outside the table. Wallet connects are reported through a one-line identify hook in your existing connect handler, so setup is a snippet plus one call rather than a new SDK, and the vendor says it works with every wallet stack including Solana. The snippet loads from the page head or through Google Tag Manager, sits behind your consent banner and honours Global Privacy Control. Converted outcomes can be pushed server-side to Google, Meta, X and TikTok through their conversion APIs, which keeps paid channels and onchain results in the same report.

The meter is tracked events, not monthly active wallets. That distinction matters when you compare it against Formo, whose Growth plan is written around 5,000 MAU, or against API products billed in credits. A busy landing page with a wallet connect on every visit burns through 10,000 events faster than a quiet app with high-value users, so check the cap against your own traffic before choosing between Starter and Pro.

The same dashboard also sells native ads billed per click from $0.25 or per 1,000 viewable impressions from $1.00, with a $50 starting budget and no subscription, plus press releases sold per release by guaranteed pickup count. Neither is required to run the analytics product.

Two caveats worth having before you commit. Full-account CSV export is a Scale feature, so on Starter and Pro you can read the dashboard and push conversions outward but you do not get the complete export. And the analytics product only launched in July 2026, so its track record is short. An independent review of the ad network published in August 2026 found publisher reach quoted at 100+, 125+ and 500+ on different pages of the same site, plus a 1.8/5 Trustpilot rating dominated by advertisers saying dashboard clicks never appeared in their own analytics. That review covers the ads side rather than the analytics side, and it argues for running a small paid test before scaling any spend.

## The best web3 analytics platforms split into five jobs

Nearly every bad purchase crosses two rows of the table below.

| The question you are answering | Tool type | Options with verified pricing |
| --- | --- | --- |
| What happened in this contract, wallet or protocol, in my own query | SQL editor | Dune (Analyst $75/mo), Allium (enterprise, custom) |
| Who is behind this wallet or entity | Labeled dashboards | Nansen (Pro $49/mo billed annually), Arkham |
| Is this chain or protocol healthy | Curated metrics | DeFiLlama (Pro $49/mo), Artemis (Investor $100/mo), Token Terminal (Pro price not published), Glassnode (about $49/mo) |
| Which campaign or channel produced this wallet | Attribution and product analytics | MintFunnel Analytics, Formo, Cookie3, Addressable ($2,000/mo) |
| How do I get this data into my own product | Indexing and APIs | The Graph, Goldsky, GoldRush ($10/mo), Moralis ($149/mo), Bitquery ($39/mo), Etherscan ($49/mo) |

A working setup is usually one broad anchor plus a specialist layer added when a question narrows. DeFiLlama for TVL and yields, Dune for the query nobody has written yet, Nansen when you need to know whether a wallet belongs to a fund or an exchange. Teams that need campaign-to-wallet attribution end up in the fourth row, and that is the row where product boundaries are least understood.

## What the tools charge, and what year two costs

| Tool | Job | Entry paid price | Free tier |
| --- | --- | --- | --- |
| Dune | SQL analytics | Analyst $75/mo ($65 annual); Plus $399/mo ($349 annual) | View-only after trial: no API exports, no data writes, no alerts |
| Nansen | Wallet labels | Pro $49/mo billed annually | Free tier available |
| Artemis | Curated metrics | Investor $100/mo | Free tier available |
| DeFiLlama | DeFi aggregation | Pro $49/mo | Free, 350+ chains |
| Glassnode | Cycle and holder metrics | Advanced around $49/mo | Not specified |
| Token Terminal | Protocol financials | Pro price not published; API custom | Free tier available |
| Allium | Enterprise SQL | Custom, enterprise sales | Not specified |
| PostHog | Web and product analytics | Usage-based | 1M events/month |
| Formo | Onchain product analytics | Not published; Growth includes 5,000 MAU | 7-day trial, then paid |
| Cookie3 | Campaign and KOL analysis | Not published; annual billing is the default | Not specified |
| Addressable | Paid wallet acquisition | $2,000/mo | None |
| The Graph | Custom indexing | $2 per 100,000 queries after the free tier | 100,000 queries/month |
| GoldRush | Multichain wallet API | $10/mo for 10,000 credits | 14-day trial, 25,000 credits |
| Moralis | Wallet and token API | $149/mo | None listed |
| Bitquery | Trading data and streams | $39/mo | 7-day trial |
| Etherscan | Explorer API | $49/mo | 3 calls/sec, 100,000 calls/day, attribution required |

Annual billing is where year two diverges from the sticker price. Dune's Analyst plan drops from $75 to $65 a month, which saves $120 across a year; Plus drops from $399 to $349 and saves $600. Nansen quotes Pro at $49 a month on annual terms. Moralis lists all three tiers as billed annually, so the monthly price it advertises does not exist as a monthly purchase. On the MintFunnel side, Starter at $950/year against twelve monthly payments of $99 ($1,188) saves $238, and the pricing page describes that as two months free.

## Free tiers: how far you get before paying

Dune's free account is the most misunderstood. After the trial it is view-only: no API exports, no data writes, no alerts. You can read public dashboards and nothing else, which makes it good for checking someone's work and useless as a data source for your own product.

PostHog gives you a genuine 1 million events a month at no cost, and no native wallet attribution, so funnels stop at the connect button. The Graph allows 100,000 queries monthly, enough for a prototype and not much more. Moralis lists no free plan at all and starts at $149.

MintFunnel's free tier is 1,000 tracked events on a single data source with no card required. That is enough to confirm the snippet fires, that wallet connects land in the dashboard, and that the attribution you see matches the numbers in your own database. It is not enough to run a live campaign through, and anyone planning real traffic should budget for Starter from the start.

[👉 Start free and check the event count against your own traffic](https://mintfunnel.co/pricing?ref=6GTQSBJV)

## How wallet attribution is actually calculated

The mechanism is the same almost everywhere. The platform collects offchain events first: page visits, referrer, campaign parameters, the wallet connect itself. When a user connects a wallet, that address gets attached to the session. The platform then watches for transactions or configured contract events from that address and credits the resulting action to whichever visit or campaign it matched.

Cookie3 documents the matching rule it uses: an onchain conversion is attributed to the closest relevant visit where the converting wallet was connected, applying last non-direct-click logic. That is a matching method, not proof of who controlled the address. Two people sharing a wallet, a smart contract executing on someone's behalf, or a user who cleared cookies before converting all break the chain of inference. Attribution depends on captured visits and wallet connections, and it degrades exactly where privacy tooling is strongest.

Dune does not connect a website visit or an ad click to a wallet conversion at all; teams that want that loop have to build the identity and attribution layer themselves. PostHog has no native wallet attribution either. If a vendor cannot show you how a specific conversion was attributed, assume the number is a guess.

[👉 See how MintFunnel's identify hook fits your wallet connect handler](https://mintfunnel.co/web3-analytics?ref=6GTQSBJV)

## Vendors shut down. Keep your exit open.

Zapper shut down on August 3, 2026, after years as the default portfolio tracker. DappRadar announced its closure on November 17, 2025 and stopped tracking chains and dapps. Messari retired its Lite and Pro tiers during 2026, leaving only custom-priced Enterprise access.

The pattern is consistent: free and low-cost tiers are the first thing to go when a vendor's economics tighten. Two habits protect you. Prefer tools that let you export raw data or query through an API, because a dashboard you cannot extract from is a dashboard you will rebuild from scratch. And check which tier unlocks export before you sign, not after. On MintFunnel that is Scale at $999/month, so if portability is a hard requirement and the budget is smaller, ask support what a partial export looks like.

## Which one to pick

- Only need TVL, yields and protocol activity: DeFiLlama's free tier covers it, and Pro at $49/month adds research tooling and custom dashboards.
- Need to write your own queries against raw chain data: Dune Analyst at $75/month, or $65 on annual billing.
- Need to know who is moving capital: Nansen Pro at $49/month billed annually.
- Need to connect campaign spend to wallet conversions and onchain value, with traffic analytics in the same place: MintFunnel Analytics, Starter if you stay under 10,000 events a month, Pro when webhooks and 50,000 events matter.
- Need wallet and token data inside your own app: The Graph for your own schema, GoldRush from $10/month for balances across 100+ chains.
- Need paid acquisition against wallet audiences with a budget to match: Addressable at $2,000/month.

Two things to confirm before you enter a card anywhere. First, whether the price shown is monthly or annual, because Dune, Nansen and MintFunnel all quote both and the gap runs to hundreds of dollars a year. Second, what the plan actually meters: tracked events, monthly active wallets, queries, credits or seats. That unit decides which tier still works after your next campaign, not the price on the page.

[👉 Compare MintFunnel Analytics plans and pick the tier that matches your event volume](https://mintfunnel.co/pricing?ref=6GTQSBJV)

## FAQ

**Is a free analytics tool enough to run on?**
For reading public data, sometimes. For operating, rarely. Dune's free tier cannot export or alert, PostHog's free million events come without wallet attribution, and MintFunnel's 1,000 events cover verification rather than a live campaign. Plan to pay as soon as the tool becomes part of a workflow.

**Why does the same tool show different chain counts in different articles?**
Because the number drifts with the date and with what the vendor chooses to display. Dune is described as covering 100+ chains in a November 2026 comparison, while its own site lists 130+ including Solana, Bitcoin, Hyperliquid, Sui, TON and Tron. Treat a chain count as a snapshot and verify the specific chain you need before buying.

**Can attribution data prove who owns a wallet?**
No. It links an onchain action to a visit where that wallet was connected. Shared wallets, contract execution and cookie clearing all break the link. Use it to compare channels against each other, not to identify individuals.

**Does MintFunnel Analytics replace Google Analytics?**
It replaces the traffic layer and extends it: sessions, sources, events and content performance, then wallet connects and attributed onchain value, with conversions pushed back to Google, Meta, X and TikTok. If you need GA4's full reporting surface for a non-crypto site, keep both.
