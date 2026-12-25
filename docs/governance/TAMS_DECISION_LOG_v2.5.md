# TAMS Decision Log v2.5

Status: Working decision register. This document does not automatically amend Governance v2.4.

## CONFIRMED

| ID | Decision | Boundary |
|---|---|---|
| D25-001 | Product scope covers PAUD, SD, SMP, SMA. | PAUD-first is implementation priority, not PAUD-only. |
| D25-002 | Shared Core is reused across levels; Academic Engine is separate per level. | PAUD, SD, SMP, SMA each have an engine. |
| D25-003 | One installation serves one institution and one education level, with a separate operational database. | No shared multi-tenant operational database. |
| D25-004 | PAUD is the first implementation priority. | Platform foundation and Shared Core still precede engine features. |
| D25-005 | SDP is a core module of Academic Reporting Engine. | One evidence source supports SDP Development Report and Rapor PAUD. |
| D25-006 | Teacher is the primary assessor and final assessment authority. | Parent evidence is supporting evidence, not an equal or weighted score. |
| D25-007 | Parents may submit factual home observations and view published reports for a verified linked child. | Parents cannot assign P1-P4 or change teacher assessment. |
| D25-008 | Principal may read authorized records and monitor follow-up. | IDN/safeguarding access is separately restricted and audited. |
| D25-009 | SUPER_ADMIN cannot access SDP or student records. | Applies to control-plane design. |
| D25-010 | Health & Growth is separate from Development Profile. | Health data is not mixed into pedagogical assessment. |
| D25-011 | No daily anecdotal-note requirement or record-volume target. | Missing notes do not mean no development. |
| D25-012 | No AI inference/runtime in TAMS. | Narrative generation is deterministic and fact-bound. |
| D25-013 | homeroomTeacherId is sufficient for MVP if it accurately represents the active responsible teacher. | Do not add generic TeacherAssignment without demonstrated need. |
| D25-014 | Parent evidence is not averaged into a numeric score. | Teacher interprets evidence and decides assessment. |

## PROPOSAL

| ID | Proposal | Required validation |
|---|---|---|
| P25-001 | Central Control Plane for instance registry/lifecycle, with isolated API and operational database per instance. | Resolve O-13, threat model, isolation tests, provisioning, cost. |
| P25-002 | Email/password with verified email as an authentication evolution. | Compare with baseline Google sign-in; test recovery, MFA, abuse, migration. |
| P25-003 | Free-tier-first; minimal spending is acceptable where security/reliability requires it. | Quota, billing, load, and failure-mode simulation. |
| P25-004 | DMS integration with personal Google Drive using drive.file. | Consent, ownership, tokens, quota, recovery, export. |
| P25-005 | New repository with clean rebuild and selective migration. | Audit legacy artifacts and migration candidates. |
| P25-006 | Conceptual monorepo boundaries for apps, packages, engines, services, infrastructure, tests. | Finalize after domain and deployment boundaries are validated. |

## UNRESOLVED

| ID | Issue | Impact |
|---|---|---|
| O-13 | Registry/control plane, database/API isolation, Administrator provisioning, replacement for static ADMIN_EMAILS, capacity and lifecycle. | Blocks production auth/RBAC and cross-instance onboarding. |
| U25-002 | Phase 0: token verification/revocation, server-only Firestore, deployment tier, quotas. | Blocks production. |
| U25-003 | Authoritative guardian-child verification source. | Parent Portal cannot trust a client-supplied studentId. |
| U25-004 | IDN/safeguarding permissions, escalation, and audit workflow. | IDN access cannot be broad or assumed. |
| U25-005 | Attachment consent, purpose, access, retention, deletion, and storage. | SDP attachments remain disabled. |
| U25-006 | Report publication, correction, immutable version snapshots, delegation. | Publication workflow remains undefined. |
| U25-007 | SMA curriculum and assessment engine details. | SMA Engine cannot be treated as complete. |
| U25-008 | SRA/BSAN and Quality & School Improvement specifications. | Do not implement from assumptions. |
| U25-009 | CP Reader parser, source/version validation, OCR strategy. | Do not claim extraction accuracy before validation. |
| U25-010 | Deployment, billing, backup/restore, disaster recovery per instance. | No real student data onboarding. |

## Change control
CONFIRMED decisions change only through explicit new approval. PROPOSAL is not authority for irreversible implementation. UNRESOLVED items affecting security, data model, isolation, or access are blockers. Record date, rationale, impact, and affected documents for every material change.

## Design corrections
Do not force a generic TeacherAssignment entity into MVP. Principal does not automatically receive IDN access. Administrator has no default access to developmental narratives. Parent evidence is not a competing score. PAUD-first does not restrict product scope.
