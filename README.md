# DataVance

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

DataVance is an Australian company (ABN 16 787 418 307) that builds data-automation APIs for Australian business documents and identifiers. Its products cover supplier invoice extraction and AP automation (DVAP), invoice fraud screening, duplicate invoice checks, 2- and 3-way purchase order matching, receipt and expense extraction (DVEX), Peppol PINT A-NZ e-invoice validation and participant lookup (DVEI), and ABN/ACN validation against the Australian Business Register (DVTX). All products share one account and one bearer API key, each has a free plan, and paid plans are priced in AUD.

**Areas:** Company · Invoices · Accounts Payable · Receipts · Expenses · E-Invoicing · Peppol · ABN Validation · Fraud Detection · Australia

## DataVance on APIs.io

Everything profiled for DataVance is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/datavance-com-au/](https://apis.io/providers/datavance-com-au/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [DataVance Approvals API](https://apis.io/apis/datavance-com-au/datavance-com-au-approvals-api/) — Approval steps in order; large invoices need at least two approvers.
- [DataVance e-Invoice Validation API](https://apis.io/apis/datavance-com-au/datavance-com-au-e-invoice-validation-api/) — Validate UBL e-invoices against the official PINT A-NZ rules and inspect the rule catalogue.
- [DataVance ERP Export API](https://apis.io/apis/datavance-com-au/datavance-com-au-erp-export-api/) — Export an invoice in the field layout of SAP, NetSuite, Xero, Dynamics, Oracle, QuickBooks, MYOB or Sage, as JSON, CSV or XML.
- [DataVance Peppol Participant Lookup API](https://apis.io/apis/datavance-com-au/datavance-com-au-peppol-participant-lookup-api/) — Check whether an ABN, NZBN or participant id can receive e-invoices on the Peppol network.
- [DataVance Purchase Orders & Receipts API](https://apis.io/apis/datavance-com-au/datavance-com-au-purchase-orders-receipts-api/) — Register POs and goods receipts, so invoices that name a PO are matched line by line.
- [DataVance Receipts API](https://apis.io/apis/datavance-com-au/datavance-com-au-receipts-api/) — Australian receipts to structured data: merchant, ABN, GST, totals, card last-4, category — plus ABN register and tax-invoice checks for GST claims.
- [DataVance Tax Validation API](https://apis.io/apis/datavance-com-au/datavance-com-au-tax-validation-api/) — ABN, ACN, ARBN and ARSN validation: local checksums always, register enrichment (status, GST, name match, status on a date, linked ABN, name search) when…
- [DataVance Usage & Metrics API](https://apis.io/apis/datavance-com-au/datavance-com-au-usage-metrics-api/) — Your call counts and invoice statistics, and the published accuracy benchmarks.
- [DataVance Vendors API](https://apis.io/apis/datavance-com-au/datavance-com-au-vendors-api/) — Register trusted suppliers (ABN, bank details) so the first invoice can't set the baseline the fraud checks compare against.
- [DataVance Webhooks API](https://apis.io/apis/datavance-com-au/datavance-com-au-webhooks-api/) — Signed event deliveries to your own address, retried when it doesn't answer.
- [DataVance Invoices API](https://apis.io/apis/datavance-com-au/datavance-com-au-invoices-api/) — Catch duplicate supplier invoices before payment — re-sent, re-scanned or re-keyed copies — with evidence and your own reference from the first time.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Datavance Com Au Webhooks](https://apis.io/asyncapis/datavance-com-au/datavance-com-au-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DataVance Agentic Access](https://apis.io/agentic-access/datavance-com-au/datavance-com-au-agentic-access/)

#### JSON Schema (19)

The data models the API reads and writes.

- [AbnSearchResponse](https://apis.io/schemas/datavance-com-au/datavance-com-au-abn-search-response/)
- [AbnValidateResponse](https://apis.io/schemas/datavance-com-au/datavance-com-au-abn-validate-response/)
- [AcnValidateResponse](https://apis.io/schemas/datavance-com-au/datavance-com-au-acn-validate-response/)
- [DeleteDuplicateFingerprintResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-delete-duplicate-fingerprint-result/)
- [DuplicateCheckResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-duplicate-check-result/)
- [ErrorResponse](https://apis.io/schemas/datavance-com-au/datavance-com-au-error-response/)
- [FraudCheckResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-fraud-check-result/)
- [GetInvoiceResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-get-invoice-result/)
- [GetPublishedAccuracyResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-get-published-accuracy-result/)
- [ListDuplicateFingerprintsResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-list-duplicate-fingerprints-result/)
- [ListInvoicesResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-list-invoices-result/)
- [MatchInvoiceToPurchaseOrderResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-match-invoice-to-purchase-order-result/)
- [ParticipantLookup](https://apis.io/schemas/datavance-com-au/datavance-com-au-participant-lookup/)
- [ProcessInvoiceResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-process-invoice-result/)
- [ProcessReceiptResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-process-receipt-result/)
- [RegisterVendorResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-register-vendor-result/)
- [RuleCatalogue](https://apis.io/schemas/datavance-com-au/datavance-com-au-rule-catalogue/)
- [ValidateInvoiceResult](https://apis.io/schemas/datavance-com-au/datavance-com-au-validate-invoice-result/)
- [ValidationReport](https://apis.io/schemas/datavance-com-au/datavance-com-au-validation-report/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Datavance Com Au Context](https://apis.io/jsonld/datavance-com-au/datavance-com-au-context/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [DataVance Dvap Duplicate Check Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvap-duplicate-check-overlay/)
- [DataVance Dvap Fraud Screen Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvap-fraud-screen-overlay/)
- [DataVance Dvap Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvap-overlay/)
- [DataVance Dvap Po Match Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvap-po-match-overlay/)
- [DataVance Dvei Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvei-overlay/)
- [DataVance Dvex Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvex-overlay/)
- [DataVance Dvtx Overlay](https://apis.io/overlays/datavance-com-au/datavance-com-au-dvtx-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [DataVance API Rules](https://apis.io/rules/datavance-com-au/datavance-com-au-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [DataVance Authentication](https://apis.io/security/datavance-com-au/datavance-com-au-authentication/)
- [DataVance Domain Security](https://apis.io/security/datavance-com-au/datavance-com-au-domain-security/)
- [DataVance Vulnerability Disclosure](https://apis.io/security/datavance-com-au/datavance-com-au-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [DataVance Plans Pricing](https://apis.io/plans/datavance-com-au/datavance-com-au-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [DataVance Rate Limits](https://apis.io/rate-limits/datavance-com-au/datavance-com-au-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://datavance.com.au)
- [Documentation](https://datavance.com.au/docs)
- [Getting started](https://datavance.com.au/docs)
- [API reference](https://datavance.com.au/docs/api/dvtx)
- [Pricing](https://datavance.com.au/pricing)
- [Sign up](https://datavance.com.au/signup)
- [Changelog](https://datavance.com.au/changelog)
- [Blog](https://datavance.com.au/guides)
- [Security](https://datavance.com.au/security)
- [Terms of service](https://datavance.com.au/legal/terms)
- [Privacy policy](https://datavance.com.au/legal/privacy)

## API Evangelist rating

**Kin Score 72.9** — exemplar · rubric 0.30.0 · scored 2026-12-24

| Facet | Score |
|---|---|
| Discoverability | 89.3 |
| Contract quality | 71.0 |
| Contract governance | 79.1 |
| Operational transparency | 68.6 |
| Developer ergonomics | 68.3 |
| Access clarity | 59.1 |

**Agent readiness 49.5** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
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

**Regulatory alignment 30.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/datavance-com-au/](https://apis.io/providers/datavance-com-au/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DataVance: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/datavance-com-au/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
