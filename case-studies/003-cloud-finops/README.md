# Building a Cloud FinOps Governance Framework

[Português](README.pt-BR.md) · [Portfolio index](../../README.md)

**Case 003 · December 2026**  
**Role:** Founder, Product Owner and Software Developer  
**Method:** Human-led, AI-assisted engineering

## Context

A bootstrapped music technology SaaS needed to track cloud costs, promotional funding and available capacity without treating cloud credits as sales or assumed savings. An AWS Activate grant approved in December provided an opportunity to formalize financial governance.

The challenge was to distinguish gross consumption, applied credits, estimated balances, reconciled billing and commercial revenue. Provider billing data can be provisional, delayed or subject to adjustments.

## Alternatives and decision

| Alternative | Trade-off |
| --- | --- |
| Inspect billing manually without a historical record | Simple initially, but makes reconciliation and trend review difficult. |
| Refresh provider APIs on every dashboard load | Freshness may improve, but introduces redundant calls and potential cost. |
| Persist dated observations with controlled refresh and provenance | Supports review and reconciliation while limiting unnecessary calls; requires explicit freshness and error states. |

The third approach guided the FinOps foundation. Read-only provider access and human approval of spending decisions were design principles. An estimate must remain distinct from a consolidated provider balance.

## Engineering approach

- Defined separate concepts for promotional grants, usage observations, credit estimates and reconciliation.
- Coordinated AI-assisted design and operational acceptance of an internal FinOps dashboard.
- Used persisted snapshots, controlled refresh and visibility into historical cost observations.
- Distinguished promotional credit from recurring commercial revenue and avoided equating a covered bill with zero resource consumption.
- Kept infrastructure changes and spending authorization outside the monitoring workflow.

## Documented results and boundaries

The founder reported on December 1 that the foundation was integrated and promoted, with 9/9 human acceptance checks covering the credit display, estimated and consolidated views, monthly costs, snapshot persistence and refresh cooldown. This is owner-reported historical acceptance, not an independent current audit of provider access, IAM, billing or production implementation.

An architecture handover separately recorded a promotional grant and a pending balance reconciliation. It did not establish the current hosted implementation or final balances. The case therefore makes no claim about current credit availability, actual cost savings, profitability, full billing reconciliation or complete automation. Actual account balances, spending details and private configuration are omitted.

## Independent illustrative model (synthetic USD)

| Item | Illustrative amount |
| --- | ---: |
| Promotional grant | 100.00 |
| Estimated eligible consumption | 12.00 |
| Estimated remaining credit | 88.00 |
| Consolidated applied credit | Not yet confirmed |
| Commercial revenue attributable to the grant | 0.00 |

The calculation assumes eligible consumption and no other adjustments. The estimated balance is not a final invoice, bank balance or revenue figure. A later provider observation may require reconciliation; missing data must not be silently converted into zero.

A synthetic exercise could compare a saved estimated snapshot with a later consolidated observation and flag differences without overwriting historical evidence. It could also test that a refresh within a cooldown is rejected without a provider call. These are proposed test cases, not tests executed here.

## Human and AI responsibilities

The founder defined financial constraints, approved governance decisions, coordinated AI-assisted implementation and performed operational acceptance. AI assisted with analysis, model design, implementation proposals and review. The founder did not claim independent authorship of every component or formal FinOps certification.

## Takeaway

Cloud credits extend runway but do not establish sustainable unit economics. Effective FinOps requires reliable observations, reconciliation, clear cost ownership and informed human decisions about consumption.

This original sanitized case contains no actual financial ledger, account identifiers, credentials, private architecture or proprietary code.
