# TAMS v2.5 Roadmap and Dependency Map

Status: PROPOSED. Phase status changes require dated evidence.

## 1. Principles
Phase 0 and O-13 are mandatory gates. Shared Core precedes engine features. PAUD is the first academic engine after platform foundations. Legacy code migration is selective. No real student data before security, persistence, access-scope, backup, and restore acceptance.

## 2. Stages

| Stage | Workstream | Deliverables | Exit criteria |
|---|---|---|---|
| 0A | Governance/repository | Baseline register, decision log, architecture, roadmap, agent rules | Document authority and status are clear |
| 0B | Phase 0 feasibility | Auth/token, server-only Firestore, deployment/quota, Drive, XLSX, load, recovery tests | Evidence-based PASS/FAIL report |
| 0C | O-13 | Control-plane, registry, membership, isolation, capacity model | Approved decision, threat model, test plan |
| 1 | Platform foundation | Auth, instance context, membership, RBAC/scope, audit, API contract | Contract/security tests pass |
| 2 | Shared Core | Institution, calendar, teacher, student, guardian, learning group | Persistent API, import validation, audit, tests |
| 3 | Curriculum Intelligence | CP source/reader, phase, element, TP, ATP, lesson-plan references | Provenance and traceability tests |
| 4 | PAUD Engine | PAUD administration and learning workflows | Pilot and domain validation |
| 5 | Academic Reporting + SDP | Evidence, rubric, parent contribution, follow-up, SDP report, Rapor PAUD | Role/scope tests, teacher pilot, publication audit |
| 6 | DMS | Document metadata, Drive, consent, recovery, export | Security, quota, retention, reconciliation tests |
| 7 | SD Engine | SD curriculum, assessment, reporting workflows | Level-specific acceptance and regression |
| 8 | SMP Engine | SMP curriculum, assessment, reporting workflows | Level-specific acceptance and regression |
| 9 | SMA Engine | SMA curriculum, assessment, reporting workflows | Domain validation and acceptance |
| 10 | Cross-cutting hardening | SRA/BSAN, QSI, monitoring, performance, disaster recovery | Approved specs and end-to-end acceptance |

## 3. Dependency map

```mermaid
flowchart TD
 A[Governance and repository baseline] --> B[Phase 0 feasibility]
 A --> C[O-13 architecture decision]
 B --> D[Platform foundation]
 C --> D
 D --> E[Shared Core]
 E --> F[Curriculum Intelligence]
 E --> G[PAUD Engine]
 F --> G
 G --> H[Academic Reporting and SDP]
 H --> I[DMS and publication hardening]
 H --> J[SD Engine]
 H --> K[SMP Engine]
 H --> L[SMA Engine]
 I --> M[Cross-cutting hardening and pilot]
 J --> M
 K --> M
 L --> M
```

DMS may proceed in parallel after security/consent/storage decisions; it need not block PAUD workflows that do not require attachments.

## 4. Migration strategy
Preserve after review: domain decisions, validated curriculum/TP/ATP logic, UI patterns passing usability/accessibility review, deterministic generators with tests, and document parsers passing security/provenance/accuracy review.

Refactor/replace: localStorage with asynchronous API repositories; mocks with contract-backed services; hard-coded POC accounts with identity/membership/RBAC; in-memory registry with tested persistence; conflicting enums/domain types with canonical contracts.

Do not blindly copy: unauthenticated POC endpoints, mock assessment/reporting, static role assumptions, localStorage production paths, untested OCR, or tenant/shared-database prototypes contrary to instance isolation.

## 5. Phase 0 test inventory
Token verification/expiry/revocation; verified email and recovery; server API and browser Firestore deny; instance activation/membership; SUPER_ADMIN isolation; School Access Key entropy/hash/expiry/atomic one-time redemption/revocation/rate limits/audit; Drive consent/refresh/ownership/quota/recovery/export; malformed XLSX validation; quota/cost; backup/restore; load target of 50 concurrent users; deployment-tier constraints.

## 6. No-go conditions
Stop affected production work if O-13 is unapproved, server-side access control cannot be enforced, isolation is unproven, token behavior is unresolved, persistence relies on localStorage, backup/restore is unproven, guardian-child verification is absent, IDN policy is unresolved, or attachments lack consent/retention policy.

## 7. Status tracking
All stages start as NOT STARTED. Use IN PROGRESS, BLOCKED, PASS, or FAIL only with dated test evidence and reviewer. UI screenshots alone are not completion evidence.
