# TrueNorth API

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

TrueNorth API answers business questions for Canada, Australia and the United States in one REST API: payroll deductions and withholding, sales tax and GST, product tax classification, statutory holidays and business days, postal code and ZIP code lookup, business number, ABN and EIN validation, address and shipping checks, and cross-border services such as place of supply, filing deadlines, excise and treaty withholding rates, e-invoicing mandates and customs duty rates. Keys are country scoped (Canada, Australia, United States) and draw from one shared credit balance, one credit per successful answer, with the remaining balance returned in the X-Credits-Remaining header. The same services are exposed as tools on a remote Model Context Protocol server over Streamable HTTP, called with the caller's own TrueNorth key. A Windows app is available on the Microsoft Store (https://apps.microsoft.com/detail/9PCF33SPMVH0) and an Android app on the Amazon Appstore.

**Areas:** Company · Business · Payroll · Tax · Canada · Australia · United States

## TrueNorth API on APIs.io

Everything profiled for TrueNorth API is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/truenorthapi-ca/](https://apis.io/providers/truenorthapi-ca/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [TrueNorth API Business Days API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-days-api/) — Canadian business day calculations. Whether a date is a business day, the next business day, and business day counts over a range, by province.
- [TrueNorth API Coverage API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-coverage-api/) — What this server covers, and how it charges and refuses. The server's own coverage statement, compiled from its public OpenAPI spec and its scope lists. For…
- [TrueNorth API Holidays API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-holidays-api/) — Canadian public holidays. Statutory holidays for Canada, federal or by province and territory, for a given year.
- [TrueNorth API Payroll API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-payroll-api/) — Canadian payroll calculator. Paycheque deductions for any province: income tax, CPP or QPP, and EI, with net pay, per pay period or annual.
- [TrueNorth API Business API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-api/) — Business registers, addresses, licences and program screening.
- [TrueNorth API Business Numbers API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-numbers-api/) — Business number, ABN and EIN validation.
- [TrueNorth API Payroll Book API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-payroll-book-api/) — The caller's own payroll book. Businesses, employees and runs.
- [TrueNorth API Postal Codes API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-postal-codes-api/) — Postal code, postcode and ZIP code intelligence.
- [TrueNorth API Records API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-records-api/) — The Records API from TrueNorth API, for records.
- [TrueNorth API Reference Data API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-reference-data-api/) — Rates and limits published by official sources.
- [TrueNorth API Tax API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-tax-api/) — Sales tax, GST, classification, nexus, excise and corporate tax answers.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [mcp](https://apis.io/servers/truenorthapi-ca/mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TrueNorth API Agentic Access](https://apis.io/agentic-access/truenorthapi-ca/truenorthapi-ca-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [AnswerReceipt](https://apis.io/schemas/truenorthapi-ca/truenorthapi-ca-answer-receipt/)
- [PayrollRun](https://apis.io/schemas/truenorthapi-ca/truenorthapi-ca-payroll-run/)
- [PayrollRunCreateRequest](https://apis.io/schemas/truenorthapi-ca/truenorthapi-ca-payroll-run-create-request/)
- [PayrollRunVoidRequest](https://apis.io/schemas/truenorthapi-ca/truenorthapi-ca-payroll-run-void-request/)
- [PayrollRunVoidResult](https://apis.io/schemas/truenorthapi-ca/truenorthapi-ca-payroll-run-void-result/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Truenorthapi Ca Context](https://apis.io/jsonld/truenorthapi-ca/truenorthapi-ca-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [TrueNorth API API Rules](https://apis.io/rules/truenorthapi-ca/truenorthapi-ca-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [TrueNorth API Authentication](https://apis.io/security/truenorthapi-ca/truenorthapi-ca-authentication/)
- [TrueNorth API Domain Security](https://apis.io/security/truenorthapi-ca/truenorthapi-ca-domain-security/)
- [TrueNorth API Vulnerability Disclosure](https://apis.io/security/truenorthapi-ca/truenorthapi-ca-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [TrueNorth API Plans Pricing](https://apis.io/plans/truenorthapi-ca/truenorthapi-ca-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://truenorthapi.ca)
- [Documentation](https://truenorthapi.ca/endpoints)
- [Getting started](https://truenorthapi.ca/services)
- [Pricing](https://truenorthapi.ca/pricing)
- [Sign up](https://truenorthapi.ca/auth)
- [Changelog](https://truenorthapi.ca/changelog)
- [Terms of service](https://truenorthapi.ca/terms)
- [Privacy policy](https://truenorthapi.ca/privacy)

## API Evangelist rating

**Kin Score 54.1** — developing · rubric 0.35.0 · scored 2026-12-12

| Facet | Score |
|---|---|
| Discoverability | 85.0 |
| Contract quality | 69.4 |
| Contract governance | 22.0 |
| Operational transparency | 23.8 |
| Developer ergonomics | 45.8 |
| Access clarity | 61.7 |

**Agent readiness 53.0** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | near-conformant (partial credit) |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | yes |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |

**Regulatory alignment 30.4** — Employment & Payroll

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/truenorthapi-ca/](https://apis.io/providers/truenorthapi-ca/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TrueNorth API: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/truenorthapi-ca/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
