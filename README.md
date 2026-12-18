# Titan Quotes — Cleaning Quote & Cost Calculator

**Status:** planned · Suite release 2 · Post-MVP P1 · Cleaning only.

A standalone WordPress tool for cleaning businesses to turn property details, room counts, condition and optional extras into transparent indicative cost ranges and structured quote requests. It provides useful local estimating without requiring a CRM or booking platform.


## Titan Zero WordPress plugin suite

**Five independent plugins, one business operating system.** See the [canonical suite specification](https://github.com/Masterleeaus/Titan-Zero/blob/main/docs/WORDPRESS_PLUGIN_SUITE.md) and [suite roadmap #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121).

| Proposed release | Product / repository | Local purpose | Optional hosted workflow |
| --- | --- | --- | --- |
| 1 | [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) | Booking, enquiries, customers, reminders | Enquiry/booking to payment |
| 2 | [Titan Quotes](https://github.com/Masterleeaus/Titan-Quotes) | Cleaning cost calculator, estimate requests | Estimate to three-tier quote |
| 3 | [Titan Checklists](https://github.com/Masterleeaus/Titan-Checklists) | Cleaning checklists, inspections, evidence | Completion to QA/invoice draft |
| 4 | [Titan Money](https://github.com/Masterleeaus/Titan-Money) | Manual invoices and payment tracking | Completion to collected payment |
| 5 | [Titan Safety](https://github.com/Masterleeaus/Titan-Safety) | Reviewed methods, surfaces and SDS reference | Cited knowledge; method planning subject to approval |

All five work independently and permanently locally; no mandatory sibling or Titan account. Optional hosted workflows use one verified site/company binding, bundled versioned connector, native subscription, AI budget, trial ledger and canonical record writers. Scheduling provides direct paid access to native quotes, invoices and payments without installing siblings. Existing Assistant and Team pricing and approval rules remain unchanged. No local trialware, duplicate ledger, AI/RAG/workforce, or sixth required connector. The first plugin and core MVP remain independent release priorities; Safety remains conditional on owner and qualified content approval. See [trial #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113) and [connector #597](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/issues/597).

## Intended local features

- Editable regular domestic, deep clean, bond/end-of-lease and commercial service profiles.
- Configurable task quantities, units, owner-supplied labour/production rates, condition adjustments, equipment/consumables, travel, minimum charge and margin rules.
- Customer-facing accessible calculator, room-by-room add-ons and scope/exclusions; optional consented photo upload and quote request.
- Local estimate drafts, printable/shareable ranges, assumptions and clear distinction between indicative estimate and accepted quote. No invented rates, tax registration or binding price promises.
- Transparent optional PayID, bank transfer and cash incentives based on verified owner policy and real savings; no payment processing or local invoice ledger.

## Optional Titan Zero connection

Enquiry-to-three-tier quote draft trial (Budget / Standard / Professional), using approved Service DNA and native costing. Native quote acceptance, booking, invoices and reconciliation remain in Titan Zero. No automatic sends or financial actions. Paid Assistant and Team upgrade via the same account.

## Explicit exclusions

No booking calendar, full CRM, local AI/RAG engine, autonomous agents, binding financial ledger, non-cleaning verticals or new subscription system. Do not port the entire native estimator; local calculator is a distinct deterministic acquisition tool.

Roadmap owner: [Titan Zero #1122](https://github.com/Masterleeaus/Titan-Zero/issues/1122). Dependencies: #792/#876/#878 estimating; #1115 fee-free collection; #1120 trials. Public API rollout #1117 is not a dependency.

## Platform boundaries

- Free local features work indefinitely without an account, internet connection, licence server, another plugin, AI provider or paid subscription.
- Optional Titan Zero hosted services require explicit informed opt-in and scoped site/company authorization. The shared connector is a bundled GPL-compatible library, not a mandatory sibling plugin. No tracking, automatic installations, remote executable code, public branding links without consent, or local trialware.
- One native Titan Zero identity, subscription, AI budget, trial-run ledger and canonical business record authority. Use internal versioned contracts; public developer API commercialisation is last priority.
- Hosted trials are draft-only and subject to approved funding, run caps, consent and human review. No automatic sending, booking, invoice issuance, payment or autonomy grants. Free local functionality remains unaffected after expiry. Assistant and Team retain their existing commercial and authority rules; single-workflow pricing is not approved.
- Cleaning verticals only; use approved, licensed cleaning knowledge. Do not import unrelated Skilled verticals or duplicate native finance, scheduling, RAG or workforce engines.

## Development and release

This repository is a development project; no installable release or WordPress.org approval is claimed yet. Inspect and reuse compatible existing source with provenance and licence review before building. Use isolated development/test installations, independent review, exact-head CI and a reproducible ZIP. Implement WordPress capability checks, nonces, validation/sanitization, output escaping, prepared SQL, secure media access, accessible UI, privacy export/erasure and explicit uninstall behavior. Test clean/upgrade/uninstall, network-denied standalone use, coexistence and supported WordPress/PHP versions. Document actual compatibility and external service terms before release. GPL-compatible code and dependency assets are required; confirm licence provenance before import.

Directory review is sequential, with the existing bookings/enquiries plugin first. Do not submit incomplete or near-duplicate packages. Review [Plugin Guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) and [Developer FAQ](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/).

Work through GitHub issues and the shared Titan Zero project coordination workflow; preserve existing active claims, use independent PR review and do not publish private workspace links or credentials.

## Related projects

- [Titan Zero](https://github.com/Masterleeaus/Titan-Zero) — native business and intelligence authority
- [Scheduling & Enquiries Manager](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager) — first Free plugin
- [Shared plugin suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121)
- [Hosted trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120)
- [Cleaning knowledge #1118](https://github.com/Masterleeaus/Titan-Zero/issues/1118)
- [Skilled](https://github.com/Masterleeaus/Skilled) — approved cleaning knowledge donor

Product site: https://titanzero.io · Connected application: https://titanzero.pro

## Product specification and delivery map

Directory-facing title: Titan Quotes — Cleaning Quote & Cost Calculator. Proposed tags: cleaning, quote calculator, cost estimator, cleaning service, price calculator. Short description: Interactive cleaning cost estimator with editable service presets, add-ons, photos and instant price ranges.

- Q01 foundation: local business/settings, request storage, migrations, permissions, shortcode/block registration; assess existing donor source before import.
- Q02 calculator: regular domestic, deep/spring, bond/end-of-lease and small commercial presets; owner-editable base rates, bedrooms/bathrooms, m²/rooms, condition bands, fixed extras (oven/fridge/carpets/windows), frequency/first clean, minimum and travel, labour time and deterministic range. Separate estimate from binding quote, validate money/units/tax, no AI.
- Q03 capture: multi-step mobile estimator with live range and indicative duration, postcode/contact/service, notes/photos optional, privacy consent, private validated media, honeypot/rate limits, local request list New/Reviewed/Sent/Archived, owner/customer summary email, CSV export. No binding booking.
- Q04 review: editable, printable estimate, scope/exclusions, assumptions, rate snapshot; optional manually configured distinct scope options and payment incentives only from real savings. No issued native quote or payment.
- Q05 hosted trial: submitted estimate → native Service DNA three-tier Budget/Standard/Professional draft with itemized scope, hours, missing details and margin checks; owner review/export. Never auto-send; upgrade directly to native accepted quote/booking/payment. Show qualification notice and actual ROI, no invented rates.
- Q06 release: independent network-denied, WordPress privacy/security/media, responsive and coexistence tests, reproducible package.

Native source pointers: [quote store](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/modules/business/quote-create-store.mjs), [quote lifecycle](https://github.com/Masterleeaus/Titan-Zero/blob/main/server/modules/business/quote-lifecycle.mjs), [costing donor](https://github.com/Masterleeaus/Titan-Zero/tree/main/Workforce-Source/port/teams/financial-engine-v0.4.0), [#792](https://github.com/Masterleeaus/Titan-Zero/issues/792), [#1118](https://github.com/Masterleeaus/Titan-Zero/issues/1118). Source presence is not implementation evidence.

## Five-plugin acquisition contract — 19 December 2026

The suite is Scheduling & Enquiries Manager → Titan Quotes → Titan Checklists → Titan Money → Titan Safety (proposed sequential release order). Each plugin is independently useful and permanently free locally. Scheduling remains the primary release; any customer can upgrade there to the full native Titan Zero plan without installing siblings. No fifth subscription, local trialware, mandatory account, tracking, remote licence or public API dependency.

Use the existing Scheduling [pairing contract](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/CENTRAL-COMPANY-PAIRING.md) and [signed entitlements](https://github.com/Masterleeaus/Scheduling-Enquiries-Manager/blob/main/docs/AI-SERVICES-ENTITLEMENT-AND-DOWNGRADE.md) as the SDK baseline. Proposed shared `titanzero_site_connection` metadata, separate protected credentials, versioned namespaced bundled SDK, migration from verified legacy pairing without forced re-pair, explicit plugin-specific consent and scopes, one canonical company/site identity, one subscription and company-wide trial/budget ledger. No duplicate cron, sync or record writers; uninstall one plugin without disconnecting siblings. Local standalone functions continue after expiry, outage or disconnect; never silently duplicate an uncertain remote write. Native Titan Zero owns connected business records, AI and financial effects. Existing Assistant A$79 BYOK/A$99 managed and Team A$199 BYOK/A$249 managed; both funding modes require an owner-configured monthly company AI budget and per-request domain/field limits; managed additionally requires an approved internal cost ceiling. No fixed included provider-cost allowance is approved. Communications are customer-funded. No new workflow pricing authorized.

Trial design: opt-in genuine hosted service, proposed 10 successful usable drafts per approved workflow after funding and review, atomic reservation, bounded retries, actual provider-cost accounting, no quota reset across sites/plugins for same business, human review/export only; no trial send, issue, booking, payment or autonomy. ROI receipts report actual delivered drafts, separately measured/estimated time savings, potential vs accepted vs collected amounts, no invented ROI. Local feature availability never changes. See [suite #1121](https://github.com/Masterleeaus/Titan-Zero/issues/1121), [trials #1120](https://github.com/Masterleeaus/Titan-Zero/issues/1120), [workflow products #1113](https://github.com/Masterleeaus/Titan-Zero/issues/1113), [billing #707](https://github.com/Masterleeaus/Titan-Zero/issues/707) and [admission #1089](https://github.com/Masterleeaus/Titan-Zero/issues/1089).

Track source provenance, test evidence and PRs per issue. Use the Universal Workspace project coordination process (do not publish private URLs). Verify local network-denied, coexistence, uninstall, signed authorization, tenant isolation, privacy, accessibility and WordPress Plugin Check. Sequential submission only after earlier release, owner approval and actual review; no approval implied.
