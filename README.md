# Engineering Case Studies

Independent, public engineering case studies focused on technical decisions, quality practices, and human-led AI-assisted work.

## Current status

Documentation portfolio. Six bilingual, owner-authorized case studies cover storage persistence, editorial discovery, cloud cost governance, incremental software delivery, human-led AI governance and product discovery for growth. This repository contains no commercial application implementation.

## Scope

Case studies explain context, constraints, alternatives, decisions, evidence, and limitations. Production outcomes reported by the owner are distinguished from independently reproducible demonstrations.

## Case study index

| ID | Study | Topics | Languages |
| --- | --- | --- | --- |
| 001 | When an S3 Lifecycle Policy Breaks SaaS Persistence | AWS S3, data integrity, backend, release engineering | [English](case-studies/001-cloud-storage/README.md) · [Português](case-studies/001-cloud-storage/README.pt-BR.md) |
| 002 | When SEO Becomes an Engineering Problem | Angular SSR, discovery graphs, Firestore, QA | [English](case-studies/002-angular-ssr-seo/README.md) · [Português](case-studies/002-angular-ssr-seo/README.pt-BR.md) |
| 003 | Building a Cloud FinOps Governance Framework | Cloud FinOps, reconciliation, observability, cost governance | [English](case-studies/003-cloud-finops/README.md) · [Português](case-studies/003-cloud-finops/README.pt-BR.md) |
| 004 | Evolving a production SaaS while preserving legacy functionality | Software engineering, QA, release management, AI workflows, FinOps | [English](case-studies/004-saas-evolution/README.md) · [Português](case-studies/004-saas-evolution/README.pt-BR.md) |
| 005 | Human-Led AI Engineering & Governance | AI coordination, context engineering, LLM quality assurance, human authorization | [English](case-studies/005-ai-governance/README.md) · [Português](case-studies/005-ai-governance/README.pt-BR.md) |
| 006 | From Engineering to Growth: Human-Led Product Discovery and UX Qualification | Product engineering, UX QA, AI collaboration, growth measurement | [English](case-studies/006-engineering-to-growth/README.md) · [Português](case-studies/006-engineering-to-growth/README.pt-BR.md) |

## Editorial format

Each study lives under `case-studies/<id>-<topic>/` with an English `README.md` and, when available, a `README.pt-BR.md`. Include context, alternatives, decisions, evidence scope, limitations, and human/AI attribution. Use original, sanitized documentation and independently constructed illustrative examples. Internal evidence and commercial artifacts are not distributed here.

## Working principles

- Human-led decisions, explicit acceptance criteria, AI assistance where useful, and independent review.
- Evidence-based validation with actual commands and results; test-driven verification where applicable.
- PASS / HOLD / FAIL gate decisions before a change is proposed for merge.

Case studies must use original diagrams and synthetic or publicly reusable data. Remove identifying customer, employee, operational, and infrastructure details before publication; do not imply a fictional example is a production result.

## Security and independence

This portfolio is independent of commercial RQS work. Sanitized, owner-authorized narratives may discuss professional experience without distributing commercial implementation or internal evidence. Never use proprietary RQS Studio code, production systems, real customer data, or credentials. Use synthetic data and independent implementations. See `SECURITY.md` and `AGENTS.md`.

## Contributing

See `CONTRIBUTING.md` for pull request and validation expectations. Human authorization is required before merging.

## License

Copyright (c) 2026 Ana Raquel de Holanda Barros.

Original written documentation and original diagrams are licensed under Creative Commons Attribution 4.0 International. Software examples and third-party materials require separate licensing.

SPDX-License-Identifier: CC-BY-4.0

See [LICENSE](LICENSE) for the applicable terms.

No license is granted by this repository to proprietary RQS Studio assets, commercial infrastructure, trademarks, music, literary works outside the stated scope, or third-party materials without appropriate rights.
