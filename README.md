# treg mcp review: what the 10 MCP tools cost per call, which misses get billed, and whether $1 of credit is enough to test it

Treg (treg.to) does not sell a subscription. You prepay a team balance, each catalog call is billed at the provider's listed rate, and a new verified account starts with $1.00 of credit. Connecting it to Claude Code is one command pointed at Treg's MCP endpoint, and claude.ai or ChatGPT add the same endpoint as a custom connector that opens an OAuth sign-in on first connect.

That is the whole commercial model, and it is why a normal "which plan should I buy" review does not apply here. What follows is the treg mcp review that actually matters before you top up: what the server exposes, what each unit of billing means, where a run's cost outgrows your estimate, and the parts of the catalog that are thinner than the endpoint count suggests.

> **Short version:** there is no plan to choose. Put in the smallest balance, keep the per-call ceiling (default $1 per call via `X-Treg-Route-Max-Cost`), and spend the free $1.00 on three endpoints whose market price you already know: one email finder, one keyword lookup, one backlink pull. Compare the settled cost in the response header against what the provider charges on its own pricing page. 👉 [Start with the $1.00 credit and check per-endpoint rates](https://go.treg.to/frvps)

## What Treg's MCP server actually exposes

Treg is a data and tool gateway with three front doors: an MCP server, an HTTP API, and a CLI. All three sit on one token and one prepaid balance, so an agent in Claude Code and a script in CI draw from the same account.

The MCP surface deliberately exposes **10 tools**, not the whole catalog: `catalog_search`, `catalog_get`, `call`, `call_media`, `resources_list`, `balance`, `my_tools`, `catalog_request`, `feedback`, `review`. Publishing 3,500-plus endpoints as individual tools would flood the context window, so the design is search-first. An agent searches by job ("backlinks for a domain"), reads the endpoint contract and price, then calls it.

There are two MCP surfaces and they are not the same product. The main one gives the agent the catalog plus your team's registered tools and imported skills. A narrower v2 surface is aimed at client directories: curated catalog endpoints only, no image, video or audio generation, and read calls separated from write calls so the assistant can tell a lookup from a post.

Setup paths differ by client. Local coding agents can use the `treg` CLI, shipped as the Python package `tools-registry`. In version 0.31.0 it requires **Python 3.12 or 3.13 and excludes 3.14**, which matters if your dev environment already moved ahead. Hosted assistants use the remote connector and OAuth.

Third-party measurement of the hosted server is thin but consistent. INITE Atlas read the server on 2026-12-04, found it answering and requesting OAuth, and noted that the tool list is only visible after sign-in. Its daily checker got a response on 18 of 18 checks with a median first answer of 76 ms, and graded it A at 90/100, with 22 of 32 checks judged and 2 failed. The public OpenAPI spec listed 184 paths on the same date. None of that measures whether a given data provider returns good data.

## Pricing: a prepaid balance, not a plan menu

Treg's pricing page exists, but it describes a balance rather than a menu. There are no seats, no monthly fee, and no tier that unlocks more endpoints. The markup commitment (0% over the provider's own rate) is written into the terms, and in a Hunter spot check the per-call price matched Hunter's own Starter rate exactly.

Rates below were read from endpoint pages on 2026-10-28. Prices move, and each endpoint carries its own rate and last-checked stamp, so confirm the row you care about before a large run.

| Billing item | Rate and unit | Catch to know | Entry |
| --- | --- | --- | --- |
| New verified account credit | $1.00, one time, no card | Once per account, not monthly | [Open an account](https://go.treg.to/frvps) |
| Prepaid team balance | Provider's listed rate, 0% markup per terms | No monthly fee, no seat fee, no minimum commitment | [Add balance](https://go.treg.to/frvps) |
| BYOK (your own provider key) | $0 metered | Your provider still bills you; receipts show the shared-key rate for comparison | [See how BYOK is billed](https://go.treg.to/frvps) |
| OAuth to your own accounts | Free | Covers GA4, Search Console, Google Ads, Meta Ads, LinkedIn and similar; X through Treg's own app is billed per use by X | [Connect your accounts](https://go.treg.to/frvps) |
| Work email find (routed, 25 providers) | $0.000495–$0.15 per hit | 1 of the 25 bills misses | [Check rate](https://go.treg.to/frvps) |
| Phone find (routed, 15 providers) | $0.000495–$0.7488 per hit | No provider in this route bills misses | [Check rate](https://go.treg.to/frvps) |
| Email verify (routed, 13 providers) | $0–$0.024 per answer | 5 of 13 bill misses | [Check rate](https://go.treg.to/frvps) |
| Hunter email finder (direct) | $0.0245 per call | Equals Hunter Starter at $49 / 2,000 credits | [Check rate](https://go.treg.to/frvps) |
| Google keyword volume (routed) | $0.00179–$0.09 | Both providers in the route bill misses | [Check rate](https://go.treg.to/frvps) |
| Backlink list | $0.000179 per result (SE Ranking) to $0.024 per call (DataForSEO) | Billed per result or per call depending on provider | [Check rate](https://go.treg.to/frvps) |
| Video generation | $0.28–$0.56 per success | Amount reserved, charged only on success | [Check rate](https://go.treg.to/frvps) |

The billing unit is not uniform, and that is the single most useful thing to understand before building a loop. Some endpoints charge per call, some per successful result, some per returned row, some per keyword, some per generated asset. An agent that raises its result limit pays more without making more HTTP requests.

Every settled call returns the actual charge in the `X-Treg-Cost-Micro` header (an integer in millionths of a dollar), or `cost_usd` through MCP, plus `X-Treg-Call-Id` for reconciliation. Price before the call, real charge after it.

## What a run actually costs

Two comparisons decide whether the prepaid model saves you money.

**Hunter.** Treg charges $0.0245 per email-finder call, which is exactly Hunter Starter: $49 for 2,000 monthly credits. Hunter Growth is $149 for 10,000 credits, or $0.0149 per credit, roughly 39% below the per-call rate you pay through the gateway. If Hunter is your only data source and you burn credits every month, a direct account or BYOK is cheaper. The gateway wins when Hunter is one of six providers you touch occasionally.

**Semrush.** Semrush lists at $139 per month. Keyword volume through Treg runs about $0.0018 per keyword, so the crossover is roughly 77,000 keyword lookups per month. Very few agent workflows reach that. A 2,000-keyword batch costs about $3.60 and you never see a seat.

The number that surprises people is the cost per *usable* result. Treg's own published receipt shows a 50-company run where a gate filtered to 27 candidates before any paid step and produced 20 verified deliverable leads for **$2.33 total, or $0.12 per usable lead**. The same filter run without the gate cost $3.62 for 27 rows. The raw call is cheap; the filtering steps around it are what you are actually buying.

Miss handling in that same receipt varied by provider: Hunter, Kitt and LeadMagic settled every miss at $0.00, while Findymail billed all 27 calls at list rate including 7 misses. Same job, same gateway, different miss economics.

## Four places the bill grows faster than your estimate

**1. Misses.** A miss is a successful call that returns nothing. One of 25 email-finder providers bills for it, 5 of 13 verification providers do, and both providers in the keyword route do. Provider errors, timeouts and Treg's own 503s settle at $0, and a genuinely empty result on a per-success tool settles at $0.00. The billed miss is the case in between. Before a batch, check whether your chosen endpoint charges per success or per call, and use the stop-after-first-miss switch where it exists.

**2. Result limits.** Billing per row, per result or per keyword means the limit is a price control. Set it from the report you need, not from the maximum the endpoint allows.

**3. The $1 per-call ceiling is per call.** `X-Treg-Route-Max-Cost` caps a single routed call. A loop of 500 calls can spend $500 while every individual call stays under the cap. Budget the run separately and reconcile against the usage ledger rather than the general call log, which the integration guide warns may shed records under load.

**4. Aggregate caps are advisory under concurrency.** Per-customer spend caps are estimates, and simultaneous in-flight calls can overshoot them. Two more limits you will meet: a `share_busy` 429 means Treg's own account at that provider hit its ceiling (your key is not the problem), and `trial_allowance_reached` resets at 00:00 UTC. Treg itself sets no per-token or per-team concurrency limit. An account can own up to 10 teams, idempotency keys last 24 hours, and any response over 8 MiB that needs settlement returns a 502 without charging you.

👉 [Put a small balance in and test three endpoints before committing to a batch](https://go.treg.to/frvps)

## Catalog quality: where the data is thin

The headline counts do not agree with each other. The homepage says 4,000+ endpoints across 116 providers. The catalog page says 3,500+ tools and 4,041 endpoints. The catalog API, read on 2026-10-28, returned 113 platform pages totalling 3,558 endpoints, of which 2,256 carried a verified mark. Two independent pieces published in November put it at 4,200+ endpoints across 136 providers, and Treg's own comparison page uses 4,300+ across 140+. The most recent third-party figure is 4,200+ / 136, and the honest statement is that no single number is authoritative.

Composition matters more than the total. Of the 3,558 endpoints on platform pages, **1,685 are social data** across 33 platforms, with Douyin alone at 286. SEO and AEO is 549, enrichment 515, advertising 317, AI generation 184, e-commerce 100.

Some of that advertising block is hollow. Google Tag Manager accounts for 106 endpoints and, at the time of checking, none of them carried a verification mark. Google Business Profile showed as paused. A directory entry is not a guarantee of a working, verified route.

Two data habits to build in:

- **Emails come back unverified by default.** Add a verification step, and remember that 5 of the 13 verification providers bill misses, so the verification pass has its own cost profile.
- **Treg is a pipe, not a database.** It has no ICP search, no list building, no job-change or funding signals. What it does cover is the jobs with no official API: brand mentions inside AI answers, Google Trends, LinkedIn posts (partner-only upstream), headcount data (enterprise-only upstream).

Feedback on the discovery experience is on record. Product Hunt shows 159 upvotes, a #7 day rank and a single review at 4.0, whose complaint was that search results did not clearly show which provider was cheapest or most reliable. Treg's rankings pages now partly answer that with most-reliable and fastest views plus side-by-side comparisons for the same job. A separate review site scores the product 3.9/5 overall. There is no G2 or Capterra listing yet, which is normal for a product this young.

## License and self-hosting: Apache 2.0 with strings

The homepage says Apache 2.0 and fully open source. The LICENSE file is Apache 2.0 **plus additional terms that take precedence**, and the package metadata classifies the project as Other/Proprietary; GitHub flags the license as non-standard. At least one write-up calls it AGPL, which the repository does not support.

What the added terms allow in practice: self-hosting inside your own organisation, including commercially, is expressly permitted. Running the code as a competing hosted registry for third parties requires written permission. Calling the hosted API from inside your own product is fine.

The credential story has a similar gap between the marketing line and the code. The pinned source's local-run module documents that an owner-enabled local run can receive concrete credential material through environment variables or command arguments, and that OAuth issues a short-lived access token while refresh token and client secret stay server-side. `treg scan` previews locally; `treg upload` is what sends a tool to the server.

## How it compares, briefly

**Corsair** is the closer fit if your agent needs to act inside your own SaaS stack rather than buy data. It puts 700+ signed-in apps behind one MCP URL with at most 19 tools, adds built-in issues, CRM and files, and runs routines on a schedule or an event. Per-path permission modes (Read, Cautious, Strict, Open) are more granular than a spend cap. Free covers 10 connections, 100 credits a month and 5 GB of files; Pro is $20 a month for 30 connections and 10,000 credits. Treg connects about 17 of your own accounts and has **no triggers or scheduled workflows**; the agent runs the steps.

**Composio** is an action layer with managed OAuth, priced from a free tier with a monthly tool-call allowance up to a $29/month Pro plan, with per-call charges on app actions on top. **Zapier MCP** suits workflow automation across app catalogs. **Apify** suits scraping one site at scale. Going direct to DataForSEO or Hunter is cheaper once volume is predictable, at the cost of managing every key yourself.

## FAQ

**Does Treg choose the provider for me?** Routed tools do: they pick a provider, fall back on failure, and tell you which one served the call. Direct catalog endpoints do not, and some write-ups that claim Treg never switches providers are describing the direct mode only.

**Is there an SLA or uptime commitment?** No. The product is in early access with no formal uptime promise, and no published data-retention policy. The Atlas checks (18 of 18 answered, 76 ms median first answer) are a monitoring record, not a contract.

**What about GDPR and EU AI Act compliance?** A Product Hunt commenter asked exactly that and the page shows no answer. With no public retention documentation, treat it as your own diligence before sending personal data through any provider in the catalog.

**Do result URLs expire?** Yes. Treg does not store generated media, so download anything you need to keep.

**Can I resell it?** Not as a hosted registry. Self-hosting for your own team is fine.

## Which case is yours

A one-off agent batch of SEO, enrichment or social lookups: use the prepaid balance, keep the $1 per-call ceiling, set a separate run budget, and check miss billing on each endpoint before the batch. Heavy monthly use of a single provider: BYOK or go direct, because the gateway's per-call rate tracks entry-tier pricing. Agent actions inside your own apps plus scheduled jobs: that is Corsair's shape, not Treg's. A lead database with ICP filters and hiring signals: neither product is a database, and Treg says so itself.

Two things to confirm before you top up. First, the rate on the specific endpoint page, with its last-checked date, because the table above is a snapshot and prices move. Second, your run budget as a number separate from the per-call cap, since the cap will not stop a loop.

👉 [Open a Treg account, collect the $1.00 credit, and price your first three endpoints](https://go.treg.to/frvps)
