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

TrueNorth API answers business questions for Canada, Australia and the United States in one REST API: payroll deductions and withholding, sales tax and GST, product tax classification, statutory holidays and business days, postal code and ZIP code lookup, business number, ABN and EIN validation, address and shipping checks, and cross-border services such as place of supply, filing deadlines, excise and treaty withholding rates, e-invoicing mandates and customs duty rates. Keys are country scoped (Canada, Australia, United States) and draw from one shared credit balance, one credit per successful answer, with the remaining balance returned in the X-Credits-Remaining header. The same services are exposed as tools on a remote Model Context Protocol server over Streamable HTTP, called with the caller's own TrueNorth key.

**Areas:** Company · Business · Payroll · Tax · Canada · Australia · United States

## TrueNorth API on APIs.io

Everything profiled for TrueNorth API is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/truenorthapi-ca/](https://apis.io/providers/truenorthapi-ca/)** — or go straight to one of the APIs or properties below.

### APIs (47)

- [TrueNorth API Answer Receipt API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-answer-receipt-api/) — A verifiable receipt for an answer already given. Returns the server's own ledger record for a charged call, identified by the ledger entry id shown in the…
- [TrueNorth API Au Business Days API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-business-days-api/) — Australian business day calculations. Whether a date is a business day in a state, the next business day, adding business days, and counts over a range. A…
- [TrueNorth API Au Business Number API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-business-number-api/) — ABN validation with live register lookup. Validates an Australian business number. The ABN status, entity name, and GST registration are read from the…
- [TrueNorth API Au Classify Product API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-classify-product-api/) — Classify a product or service for Australian GST. Send a plain description and get back the Australian GST treatment, the rate, and whether input credits…
- [TrueNorth API Au Holidays API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-holidays-api/) — Australian public holidays. Public holidays for Australia by state and territory, for a given year.
- [TrueNorth API Au Payroll API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-payroll-api/) — Australian payroll calculator. PAYG withholding, HELP repayments, a Medicare levy estimate, and the super guarantee for an Australian pay, weekly,…
- [TrueNorth API Au Payroll Tax Threshold API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-payroll-tax-threshold-api/) — Australia state payroll tax thresholds and rates. The payroll tax threshold and rates for the 2026-27 financial year for every Australian state and…
- [TrueNorth API Au Postal Code API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-postal-code-api/) — Australian postcode intelligence. Suburbs, state, coordinates, and time zone for an Australian postcode. Also searches by suburb name.
- [TrueNorth API Au Super Guarantee API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-super-guarantee-api/) — Australia super guarantee rate and payment deadlines. The superannuation guarantee as the Australian Taxation Office publishes it. The rate schedule (12…
- [TrueNorth API Au Tax Categories API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-au-tax-categories-api/) — List the Australian GST treatments. The Australian GST treatments: taxable, GST free under Division 38, and input taxed under Division 40, each with its…
- [TrueNorth API Business Days API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-days-api/) — Canadian business day calculations. Whether a date is a business day, the next business day, and business day counts over a range, by province.
- [TrueNorth API Business Name Availability API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-name-availability-api/) — Business name register matches (Australia, live). A live match report against the Australian Business Register for a proposed business name, through the ABN…
- [TrueNorth API Business Number API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-business-number-api/) — Canadian business number validation and lookup. Validates a Canadian business number or federal corporation number, and looks the corporation up by number…
- [TrueNorth API Ca Business Register Status API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-ca-business-register-status-api/) — Canada federal corporation register status. Live register facts for a Canadian federal corporation, read at request time from Corporations Canada (ISED).…
- [TrueNorth API Calculate Tax API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-calculate-tax-api/) — Calculate Canadian sales tax. Calculates GST, PST, HST, and QST for a purchase amount in any Canadian province or territory, applying the correct rules for…
- [TrueNorth API Classify Product API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-classify-product-api/) — Classify a product description, Canada. Send a plain product description and get back the Canadian tax category, with a confidence score.
- [TrueNorth API Commercial Late Payment Floor API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-commercial-late-payment-floor-api/) — Statutory interest floor on late business payments. The statutory interest a supplier can claim on a late business-to-business payment where a statute…
- [TrueNorth API Coverage API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-coverage-api/) — What this server covers, and how it charges and refuses. The server's own coverage statement, compiled from its public OpenAPI spec and its scope lists. For…
- [TrueNorth API Customs Duty Rate API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-customs-duty-rate-api/) — Published customs duty rate for a supplied tariff code. Reads the rate the official published tariff schedule prints for a tariff code the caller supplies,…
- [TrueNorth API Einvoicing Mandate Status API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-einvoicing-mandate-status-api/) — E-invoicing mandate status by country. Whether e-invoicing is mandatory in a country, who must comply, the phased effective dates and the network or…
- [TrueNorth API Employer Notice Required API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-employer-notice-required-api/) — Statutory minimum employer notice of termination by jurisdiction. The statutory minimum notice an employer must give when terminating employment, or pay…
- [TrueNorth API Excise Rate API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-excise-rate-api/) — Federal excise duty rates for Canada, the United States and Australia. The federal excise rates the authorities publish for fuel, alcohol and tobacco, from…
- [TrueNorth API Filing Deadline API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-filing-deadline-api/) — Filing and payment deadlines for Canada, the United States and Australia. The standard deadline the tax authority publishes for a form, computed for the…
- [TrueNorth API Food Premises Rating API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-food-premises-rating-api/) — Latest official food premises inspection record by city. The latest food premises inspection record for establishments matching a name, read live at request…
- [TrueNorth API Government Program Eligibility Screen API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-government-program-eligibility-screen-api/) — Screen a business against a program's published criteria, never a decision. A screen of a business's stated facts against the structural eligibility…
- [TrueNorth API Holidays API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-holidays-api/) — Canadian public holidays. Statutory holidays for Canada, federal or by province and territory, for a given year.
- [TrueNorth API Invoice Field Requirements API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-invoice-field-requirements-api/) — Mandatory tax invoice fields by country. The fields a tax invoice must carry in Canada, Australia and the United Kingdom, taken from the tax authority's own…
- [TrueNorth API Paid Leave Minimum API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-paid-leave-minimum-api/) — Statutory minimum paid leave by jurisdiction. The statutory minimum paid leave in a jurisdiction, from its published employment standards or the Act itself.…
- [TrueNorth API Payment Rail Business Day API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-payment-rail-business-day-api/) — Payment rail business day and cut-offs. Whether a payment can settle on a given date on a given payment rail, from the rail operator's own published…
- [TrueNorth API Payroll API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-payroll-api/) — Canadian payroll calculator. Paycheque deductions for any province: income tax, CPP or QPP, and EI, with net pay, per pay period or annual.
- [TrueNorth API Place Of Supply API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-place-of-supply-api/) — GST and VAT place of supply for cross border digital services. For a foreign supplier of digital or remote services, which country's tax applies in the…
- [TrueNorth API Postal Code API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-postal-code-api/) — Canadian postal code intelligence. City, province, and area intelligence for a Canadian postal code.
- [TrueNorth API Professional Licence Status API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-professional-licence-status-api/) — Professional licence register status, ASIC financial registers. The licence register record for a name, read live at request time from the register extract…
- [TrueNorth API Shipping Check API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-shipping-check-api/) — Shipping check for a Canadian postal code. Checks a Canadian postal code and returns what a seller needs for a shipping decision.
- [TrueNorth API Statutory Interest Rate API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-statutory-interest-rate-api/) — Interest a tax authority charges on overdue tax, effective-dated. The statutory interest rate a tax authority charges on overdue tax, in the authority's own…
- [TrueNorth API Tax Categories API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-tax-categories-api/) — List the Canadian product tax categories. Returns every Canadian product tax category code with its treatment.
- [TrueNorth API Tax Fx Rate API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-tax-fx-rate-api/) — Tax purpose exchange rates published by the tax authorities. The average exchange rates the authorities themselves publish for tax conversions. The IRS…
- [TrueNorth API Treaty Withholding API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-treaty-withholding-api/) — Treaty withholding rates between Canada, the United States, Australia and the United Kingdom. The maximum withholding rates the tax treaty allows the payer…
- [TrueNorth API Us Business Days API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-business-days-api/) — United States business day calculations. Whether a date is a business day on the federal calendar, the next business day, adding business days, and counts…
- [TrueNorth API Us Business Number API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-business-number-api/) — EIN validation. Validates an employer identification number by its nine digit format and its IRS campus prefix. An EIN has no check digit and no public…
- [TrueNorth API Us Holidays API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-holidays-api/) — United States federal holidays. The 11 federal holidays for a given year, each with its observed date under the federal weekend rule.
- [TrueNorth API Us Nexus API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-nexus-api/) — Economic nexus thresholds by state. The economic nexus test a state publishes for remote sellers. The dollar threshold, the transaction threshold where one…
- [TrueNorth API Us Payroll API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-payroll-api/) — United States federal and state payroll. Federal and state payroll for one pay period. Income tax withholding per IRS Publication 15-T (2026), Social…
- [TrueNorth API Us Postal Code API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-postal-code-api/) — United States ZIP code intelligence. Primary place, state, county, and coordinates for a five digit ZIP code, from open data covering 41,488 ZIP codes.
- [TrueNorth API Us Sales Tax API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-sales-tax-api/) — Sales tax rate by ZIP code (36 states and the District of Columbia). Returns the combined destination sales tax rate for a ZIP code, or for a ZIP plus 4…
- [TrueNorth API Us Sales Tax Holidays API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-us-sales-tax-holidays-api/) — Sales tax holiday windows by state. The sales tax holiday windows the states have published, with the eligible categories, the per item price caps and the…
- [TrueNorth API Validate Address API](https://apis.io/apis/truenorthapi-ca/truenorthapi-ca-validate-address-api/) — Validate a Canadian street address. Validates a Canadian street address and returns a clear verdict with the corrected writing of the address when it checks…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [mcp](https://apis.io/servers/truenorthapi-ca/mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TrueNorth API Agentic Access](https://apis.io/agentic-access/truenorthapi-ca/truenorthapi-ca-agentic-access/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [TrueNorth API API Rules](https://apis.io/rules/truenorthapi-ca/truenorthapi-ca-rules/)

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [TrueNorth API Domain Security](https://apis.io/security/truenorthapi-ca/truenorthapi-ca-domain-security/)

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

**Kin Score 40.7** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 47.2 |
| Contract governance | 22.0 |
| Operational transparency | 14.3 |
| Developer ergonomics | 31.0 |
| Access clarity | 61.7 |

**Agent readiness 26.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | near-conformant (partial credit) |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 12.7** — Employment & Payroll

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/truenorthapi-ca/](https://apis.io/providers/truenorthapi-ca/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TrueNorth API: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/truenorthapi-ca/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
