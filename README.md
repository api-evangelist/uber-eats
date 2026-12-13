# Uber Eats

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

Uber Eats exposes a family of developer APIs through the Uber Developer
Portal that let restaurants, marketplace platforms, POS providers, and
logistics partners integrate directly with Uber Eats and Uber Direct.
The Uber Eats Marketplace APIs cover store onboarding, store status and
hours, menu management, order ingestion and fulfillment, delivery
fulfillment (Uber-courier and BYOC), promotions, and reporting. Uber
Direct (Deliveries) exposes Uber's courier network for on-demand
same-day delivery — quotes, deliveries, courier tracking, proof of
delivery, refunds, pick-and-pack, and webhook notifications. All APIs
are RESTful, JSON, and gated by OAuth 2.0 client credentials issued
from the Uber Developer Portal.

**Areas:** Uber Eats · Uber Direct · Food Delivery · Last Mile Delivery · Restaurant · Menus · Order · Fulfillment · Couriers · OAuth · Delivery · Authentication

## Uber Eats on APIs.io

Everything profiled for Uber Eats is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/uber-eats/](https://apis.io/providers/uber-eats/)** — or go straight to one of the APIs or properties below.

### APIs (15)

- [Uber Eats Integration Activation API](https://apis.io/apis/uber-eats/integration-activation/) — The Integration Activation API suite onboards merchant stores onto a partner's Uber Eats integration, connecting Uber store identifiers to a partner…
- [Uber Eats Menu API](https://apis.io/apis/uber-eats/menu-api/) — The Menu API suite lets integrations retrieve and upsert full menus for a store and update individual menu items, modifier groups, prices, suspensions, and…
- [Uber Eats Order API](https://apis.io/apis/uber-eats/order-api/) — The Order API suite handles inbound Uber Eats orders, including order accept/deny, status updates, item-level adjustments, and cancellation flows. Orders…
- [Uber Eats Delivery Partner API](https://apis.io/apis/uber-eats/delivery-partner/) — The Delivery Partner API suite handles delivery fulfillment by Uber couriers for Uber Eats orders, including courier assignment, tracking, and status…
- [Uber Eats Delivery BYOC API](https://apis.io/apis/uber-eats/delivery-byoc/) — The Delivery BYOC ("Bring Your Own Courier") API suite supports merchants and marketplace partners that use their own delivery fleet, exchanging assignment,…
- [Uber Eats Promotions API](https://apis.io/apis/uber-eats/promotions/) — The Promotions API suite creates and manages marketing campaigns and discounts on Uber Eats stores, including campaign lifecycle, targeting, and reporting.
- [Uber Eats Reporting API](https://apis.io/apis/uber-eats/reporting/) — The Reporting API suite returns transactional, financial, and performance reports for Uber Eats stores, used by merchants and marketplace partners for…
- [Uber Direct Organizations API](https://apis.io/apis/uber-eats/uber-direct-organizations/) — The Organizations API lets Uber Direct partners manage parent organizations and child accounts (e.g. multi-tenant merchants), including provisioning of API…
- [Uber Direct Courier Pick & Pack API](https://apis.io/apis/uber-eats/uber-direct-pick-and-pack/) — The Courier Pick & Pack API supports shop-and-pay style deliveries where the courier shops on behalf of the customer, including item lists, substitutions,…
- [Uber Direct Refund API](https://apis.io/apis/uber-eats/uber-direct-refund/) — The Refund API supports refund requests on completed Uber Direct deliveries, including the corresponding webhook events that notify merchants of refund…
- [Uber Direct Business Location Management API](https://apis.io/apis/uber-eats/uber-direct-business-locations/) — The Business Location Management API administers physical pickup locations associated with Uber Direct accounts, used for routing and dispatch.
- [Uber Eats & Direct Webhooks](https://apis.io/apis/uber-eats/webhooks/) — Both Uber Eats and Uber Direct send webhook events for order lifecycle, courier updates, refunds, shopping progress, and delivery status. Partners register…
- [Uber OAuth 2.0](https://apis.io/apis/uber-eats/oauth/) — Uber APIs are authenticated using OAuth 2.0. Server-to-server integrations use the client_credentials grant; user-facing integrations use the…
- [Uber Eats Customers API](https://apis.io/apis/uber-eats/uber-eats-customers-api/) — The Customers API from Uber Eats — 5 operation(s) for customers.
- [Uber Eats API](https://apis.io/apis/uber-eats/uber-eats-eats-api/) — The Eats API from Uber Eats — 9 operation(s) for eats.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Uber Eats Webhooks](https://apis.io/asyncapis/uber-eats/uber-eats-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Uber Eats Agentic Access](https://apis.io/agentic-access/uber-eats/uber-eats-agentic-access/)

#### JSON Schema (24)

The data models the API reads and writes.

- [Menu](https://apis.io/schemas/uber-eats/eats-menu/)
- [MenuItem](https://apis.io/schemas/uber-eats/eats-menu-item/)
- [Order](https://apis.io/schemas/uber-eats/eats-order/)
- [Store](https://apis.io/schemas/uber-eats/eats-store/)
- [StoreStatus](https://apis.io/schemas/uber-eats/eats-store-status/)
- [DeliveryQuoteReq](https://apis.io/schemas/uber-eats/uber-direct-delivery-quote-req/)
- [DeliveryQuoteResp](https://apis.io/schemas/uber-eats/uber-direct-delivery-quote-resp/)
- [DeliveryReq](https://apis.io/schemas/uber-eats/uber-direct-delivery-req/)
- [DeliveryResp](https://apis.io/schemas/uber-eats/uber-direct-delivery-resp/)
- [ManifestItem](https://apis.io/schemas/uber-eats/uber-direct-manifest-item/)
- [PODReq](https://apis.io/schemas/uber-eats/uber-direct-podreq/)
- [PODResp](https://apis.io/schemas/uber-eats/uber-direct-podresp/)
- [UpdateDeliveryReq](https://apis.io/schemas/uber-eats/uber-direct-update-delivery-req/)
- [DeliveryQuoteReq](https://apis.io/schemas/uber-eats/uber-eats-delivery-quote-req/)
- [DeliveryQuoteResp](https://apis.io/schemas/uber-eats/uber-eats-delivery-quote-resp/)
- [DeliveryReq](https://apis.io/schemas/uber-eats/uber-eats-delivery-req/)
- [DeliveryResp](https://apis.io/schemas/uber-eats/uber-eats-delivery-resp/)
- [Menu](https://apis.io/schemas/uber-eats/uber-eats-menu/)
- [MenuItem](https://apis.io/schemas/uber-eats/uber-eats-menu-item/)
- [Order](https://apis.io/schemas/uber-eats/uber-eats-order/)
- [PODReq](https://apis.io/schemas/uber-eats/uber-eats-podreq/)
- [Store](https://apis.io/schemas/uber-eats/uber-eats-store/)
- [StoreStatus](https://apis.io/schemas/uber-eats/uber-eats-store-status/)
- [UpdateDeliveryReq](https://apis.io/schemas/uber-eats/uber-eats-update-delivery-req/)

#### JSON Structure (13)

Data models expressed in JSON Structure.

- [Eats Menu Item Structure](https://apis.io/json-structure/uber-eats/eats-menu-item-structure/)
- [Eats Menu Structure](https://apis.io/json-structure/uber-eats/eats-menu-structure/)
- [Eats Order Structure](https://apis.io/json-structure/uber-eats/eats-order-structure/)
- [Eats Store Status Structure](https://apis.io/json-structure/uber-eats/eats-store-status-structure/)
- [Eats Store Structure](https://apis.io/json-structure/uber-eats/eats-store-structure/)
- [Uber Direct Delivery Quote Req Structure](https://apis.io/json-structure/uber-eats/uber-direct-delivery-quote-req-structure/)
- [Uber Direct Delivery Quote Resp Structure](https://apis.io/json-structure/uber-eats/uber-direct-delivery-quote-resp-structure/)
- [Uber Direct Delivery Req Structure](https://apis.io/json-structure/uber-eats/uber-direct-delivery-req-structure/)
- [Uber Direct Delivery Resp Structure](https://apis.io/json-structure/uber-eats/uber-direct-delivery-resp-structure/)
- [Uber Direct Manifest Item Structure](https://apis.io/json-structure/uber-eats/uber-direct-manifest-item-structure/)
- [Uber Direct Podreq Structure](https://apis.io/json-structure/uber-eats/uber-direct-podreq-structure/)
- [Uber Direct Podresp Structure](https://apis.io/json-structure/uber-eats/uber-direct-podresp-structure/)
- [Uber Direct Update Delivery Req Structure](https://apis.io/json-structure/uber-eats/uber-direct-update-delivery-req-structure/)

#### JSON-LD (3)

Linked-data contexts for the provider's vocabulary.

- [Uber Eats Context](https://apis.io/jsonld/uber-eats/uber-eats-context/)
- [Uber Eats Eats Context](https://apis.io/jsonld/uber-eats/uber-eats-eats-context/)
- [Uber Eats Uber Direct Context](https://apis.io/jsonld/uber-eats/uber-eats-uber-direct-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Uber Eats Vocabulary](https://apis.io/vocabularies/uber-eats/uber-eats-vocabulary/)

#### Examples (13)

Example requests and responses.

- [Eats Menu Example](https://apis.io/examples/uber-eats/eats-menu-example/)
- [Eats Menu Item Example](https://apis.io/examples/uber-eats/eats-menu-item-example/)
- [Eats Order Example](https://apis.io/examples/uber-eats/eats-order-example/)
- [Eats Store Example](https://apis.io/examples/uber-eats/eats-store-example/)
- [Eats Store Status Example](https://apis.io/examples/uber-eats/eats-store-status-example/)
- [Uber Direct Delivery Quote Req Example](https://apis.io/examples/uber-eats/uber-direct-delivery-quote-req-example/)
- [Uber Direct Delivery Quote Resp Example](https://apis.io/examples/uber-eats/uber-direct-delivery-quote-resp-example/)
- [Uber Direct Delivery Req Example](https://apis.io/examples/uber-eats/uber-direct-delivery-req-example/)
- [Uber Direct Delivery Resp Example](https://apis.io/examples/uber-eats/uber-direct-delivery-resp-example/)
- [Uber Direct Manifest Item Example](https://apis.io/examples/uber-eats/uber-direct-manifest-item-example/)
- [Uber Direct Podreq Example](https://apis.io/examples/uber-eats/uber-direct-podreq-example/)
- [Uber Direct Podresp Example](https://apis.io/examples/uber-eats/uber-direct-podresp-example/)
- [Uber Direct Update Delivery Req Example](https://apis.io/examples/uber-eats/uber-direct-update-delivery-req-example/)

#### Collections (4)

Postman and Open Collection request collections.

- [Uber Direct (DaaS) API](https://apis.io/collections/uber-eats/open-uber-direct/)
- [Uber Eats Marketplace API](https://apis.io/collections/uber-eats/open-uber-eats/)
- [Uber Direct (DaaS) Customers API](https://apis.io/collections/uber-eats/open-uber-eats-customers-api/)
- [Uber Direct (DaaS) Customers Eats API](https://apis.io/collections/uber-eats/open-uber-eats-eats-api/)

#### Overlays (2)

OpenAPI overlays, including conversational phrasing for each operation.

- [Uber Eats Customers Api Phrasing Overlay](https://apis.io/overlays/uber-eats/uber-eats-customers-api-phrasing-overlay/)
- [Uber Eats Eats Api Phrasing Overlay](https://apis.io/overlays/uber-eats/uber-eats-eats-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Uber Eats — jsonschema rules](https://apis.io/rules/uber-eats/uber-eats-jsonschema-spectral-rules/)
- [Uber Eats API Rules](https://apis.io/rules/uber-eats/uber-eats-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Uber Eats Authentication](https://apis.io/security/uber-eats/uber-eats-authentication/)
- [Uber Eats Domain Security](https://apis.io/security/uber-eats/uber-eats-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Uber Eats Scopes](https://apis.io/scopes/uber-eats/uber-eats-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Uber Eats Plans Pricing](https://apis.io/plans/uber-eats/uber-eats-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Uber Eats Rate Limits](https://apis.io/rate-limits/uber-eats/uber-eats-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Uber Eats Finops](https://apis.io/finops/uber-eats/uber-eats-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.ubereats.com/)
- [Documentation](https://developer.uber.com/docs)
- [Getting started](https://developer.uber.com/docs/eats/guides/getting-started)
- [Sign up](https://merchants.ubereats.com/s/signup/)
- [Support](https://help.ubereats.com/)
- [Blog](https://www.uber.com/newsroom/)
- [Terms of service](https://developer.uber.com/docs/riders/policies/legal)
- [GitHub](https://github.com/uber)

## API Evangelist rating

**Kin Score 45.9** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 62.6 |
| Contract governance | 27.3 |
| Operational transparency | 16.7 |
| Developer ergonomics | 47.6 |
| Access clarity | 14.9 |

**Agent readiness 28.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | documented (partial credit) |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/uber-eats/](https://apis.io/providers/uber-eats/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Uber Eats: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/uber-eats/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
