# PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

PredictionMarketAPI provides a unified real‑time API for Polymarket and Kalshi prediction markets. It offers endpoints for implied probabilities, OHLCV candles (1‑minute to 1‑day), level‑2 orderbooks, and cross‑venue spreads. The service includes a Remote MCP and tiered pricing (from $0.08 to $0.50 per 1K requests). Documentation covers authentication, rate limits, error handling, and SDKs for multiple languages.

**Areas:** Company · API · Prediction-Market · Real-Time · Polymarket · Kalshi

## PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP on APIs.io

Everything profiled for PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/predictionmarketapi-dev/](https://apis.io/providers/predictionmarketapi-dev/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Arbitrage & Microstructure API](https://apis.io/apis/predictionmarketapi-dev/predictionmarketapi-dev-arbitrage-microstructure-api/) — Real-time Polymarket vs Kalshi arbitrage scanner, L2 orderbook depth, and whale trade flow.
- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Cross-Venue Discovery & Unified Schema API](https://apis.io/apis/predictionmarketapi-dev/predictionmarketapi-dev-cross-venue-discovery-unified-schema-api/) — Normalized Polymarket & Kalshi event-contract discovery and strict unified schemas.
- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Health API](https://apis.io/apis/predictionmarketapi-dev/predictionmarketapi-dev-health-api/) — The Health API from PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP, for health.
- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Historical Candlesticks & Dossiers API](https://apis.io/apis/predictionmarketapi-dev/predictionmarketapi-dev-historical-candlesticks-dossiers-api/) — Multi-interval OHLCV implied-probability candlesticks, contract rules, and 24h movers.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Agentic Access](https://apis.io/agentic-access/predictionmarketapi-dev/predictionmarketapi-dev-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [ArbitrageSpreadItem](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-arbitrage-spread-item/)
- [MarketCandle](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-market-candle/)
- [NormalizedMarket](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-normalized-market/)
- [NormalizedOrderbook](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-normalized-orderbook/)
- [UnifiedMarket](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-unified-market/)
- [WhaleTrade](https://apis.io/schemas/predictionmarketapi-dev/predictionmarketapi-dev-whale-trade/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Predictionmarketapi Dev Context](https://apis.io/jsonld/predictionmarketapi-dev/predictionmarketapi-dev-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP API Rules](https://apis.io/rules/predictionmarketapi-dev/predictionmarketapi-dev-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Authentication](https://apis.io/security/predictionmarketapi-dev/predictionmarketapi-dev-authentication/)
- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Domain Security](https://apis.io/security/predictionmarketapi-dev/predictionmarketapi-dev-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP Plans Pricing](https://apis.io/plans/predictionmarketapi-dev/predictionmarketapi-dev-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://predictionmarketapi.dev/)
- [Documentation](https://predictionmarketapi.dev/docs)
- [Pricing](https://predictionmarketapi.dev/pricing)
- [Sign up](https://predictionmarketapi.dev/signup)
- [Terms of service](https://predictionmarketapi.dev/terms)
- [Privacy policy](https://predictionmarketapi.dev/privacy)
- [Status](https://predictionmarketapi.dev/status)

## API Evangelist rating

**Kin Score 54.7** — strong · rubric 0.47.0 · scored 2027-01-01

| Facet | Score |
|---|---|
| Discoverability | 88.3 |
| Contract quality | 70.5 |
| Contract governance | 79.1 |
| Operational transparency | 14.3 |
| Developer ergonomics | 20.9 |
| Access clarity | 59.1 |

**Agent readiness 52.6** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | flavored (partial credit) |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | full |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |
| Account Automation | na |
| Health API | yes |
| Credential Identity API | na |
| OpenAPI Self Served | na |
| Key Lifecycle API | na |
| Webhook Operations | na |

**Regulatory alignment 20.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/predictionmarketapi-dev/](https://apis.io/providers/predictionmarketapi-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for PredictionMarketAPI — Polymarket & Kalshi Real-Time Odds MCP: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/predictionmarketapi-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
