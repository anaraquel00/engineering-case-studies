# When an S3 Lifecycle Policy Breaks SaaS Persistence

[Português](README.pt-BR.md) · [Portfolio index](../../README.md)

**Case 001 · November 2026**  
**Role:** Founder, Product Owner and Software Developer  
**Method:** Human-led, AI-assisted engineering

## Context and failure

A music technology SaaS allowed users to save audio projects and restore them later. A restoration failure revealed a mismatch between application persistence and object storage retention: a short-lived S3 expiration policy intended for temporary processing also affected persistent audio assets. Relational metadata remained after the underlying objects disappeared.

The symptom was a failed restore; the root cause was a storage lifecycle that did not match the product contract. Treating the symptom only at the API or UI layer would not restore missing bytes.

## Alternatives and decision

| Alternative | Trade-off |
| --- | --- |
| Change the error response | Improves messaging but leaves the data integrity problem unresolved. |
| Remove expiration globally | Preserves objects but weakens cleanup for temporary processing. |
| Separate persistent and temporary workloads | Aligns retention with product semantics; requires migration planning, access control and quota reconciliation. |

The third approach was adopted. Persistent projects use dedicated storage with application-managed deletion; temporary processing retains a short expiration policy. Application-managed cleanup must respect references, revision checks and quota accounting.

## Engineering and release approach

- Investigated the relationship between relational metadata, object existence and project restore behavior.
- Coordinated storage separation, scoped access permissions and plan-based quota handling.
- Qualified the change in staging before production promotion. The historical report describes a minimal overlay on a previously validated container artifact and exact digest verification during promotion rather than an unnecessary full rebuild.
- Exercised upload, save, restore, download and deletion as a complete application lifecycle.
- Reconciled a legacy project whose metadata still accounted for assets that had already expired, using the application deletion contract instead of direct database deletion.

## Documented results

| Evidence | Reported outcome | Scope |
| --- | --- | --- |
| Save/restore round trip | Matching SHA-256 of original and restored audio | Specific historical production test. |
| Deletion and cleanup | No pending assets; tested object removed | Exercised project lifecycle. |
| Restore after deletion | HTTP 410 Gone | Tested deleted resource. |
| Legacy quota reconciliation | Project slot and associated accounted storage released | Specific historical inconsistent project. |

These outcomes were recorded in the founder's November engineering account. They are not independently reproduced here. The repair did not recover previously expired bytes, and a successful round trip does not establish universal durability or disaster recovery guarantees. No cost reduction or availability percentage is claimed.

## Independent illustrative model

The following retention model is hypothetical and does not describe real resource names, settings or customer data:

| Object class | Expected invariant |
| --- | --- |
| Temporary processing artifact | Eligible for expiration after a defined retention window. |
| Referenced project asset | Retained while its valid project reference exists. |
| Deleted project asset | Reclaimed through authorized, reference-aware cleanup. |

A synthetic regression exercise could create a reference and object, simulate expiration, check that restore fails visibly, and validate a retention policy that protects persistent assets. No executable test is supplied or claimed to have run in this portfolio.

## Human and AI responsibilities

The founder directed the product and retention requirements, coordinated AI-assisted investigation and implementation, authorized scoped operations, and reviewed release and integrity evidence. AI assisted with analysis, implementation proposals, scripts and review; independent authorship of all code is not claimed.

## Takeaway

Storage retention is part of the product's data contract, not just an infrastructure cost setting. Persistence, authorization, cleanup and quota accounting must remain consistent across layers.

This original, sanitized portfolio account contains no proprietary source, private infrastructure identifiers or internal artifacts.
