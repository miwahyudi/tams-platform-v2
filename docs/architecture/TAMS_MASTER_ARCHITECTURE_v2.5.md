# TAMS Master Architecture v2.5

Status: PROPOSAL — not an amendment to Governance v2.4.  
Product scope: PAUD, SD, SMP, SMA.  
Implementation priority: PAUD.

## 1. Goals
TAMS is a school administration and academic platform for multiple education levels. Reuse common capabilities without combining institution operational data; preserve curriculum traceability; enforce server-side authorization; and operate without AI inference/runtime.

## 2. Platform and instance boundary
CONFIRMED: one installation serves one institution and one education level. Each installation has its own operational database and configuration.

PROPOSAL: a central Control Plane manages instance registry and lifecycle metadata. Each instance has its own operational API and database. The Control Plane must not expose student or academic content to SUPER_ADMIN. This topology remains subject to O-13 and Phase 0.

```text
TAMS Portal
    |
Identity / Entry
    |
Central Control Plane (registry and lifecycle metadata)
    |----------------|----------------|
PAUD Instance     SD Instance       SMA Instance
API + DB          API + DB          API + DB
    |                 |                 |
Shared Core + level-specific Academic Engine
```

## 3. Shared Core and Academic Engines
Candidate Shared Core capabilities: institution profile, membership, role/permission, academic calendar, teacher/student/guardian/learning-group master data, audit, notifications, and document metadata.

Separate engines:
- PAUD Engine
- SD Engine
- SMP Engine
- SMA Engine

Shared Core is code/domain reuse, not a shared operational database across institutions.

## 4. Curriculum Intelligence
Traceability: Official CP Source → Fase → Elemen CP → TP → ATP → Modul Ajar.

Requirements:
- preserve source document, issuer, version, and extraction provenance;
- preserve official Elemen CP structure;
- TP references source CP and Elemen CP;
- ATP stores TP sequence/progression;
- lesson plan references TP/ATP;
- six developmental aspects are analytical tags, not replacements for official CP elements;
- extraction/OCR output requires review and validation.

Three official CP Fase Fondasi elements:
1. Nilai Agama dan Budi Pekerti.
2. Jati Diri.
3. Dasar-Dasar Literasi, Matematika, Sains, Teknologi, Rekayasa, dan Seni.

## 5. Academic Reporting and SDP
SDP is a core module in Academic Reporting Engine. One evidence source supports two outputs: SDP Development Report and Rapor PAUD.

Evidence may include teacher observation/assessment, parent contribution, and follow-up. Teacher remains the primary assessor and final authority. Parent evidence is supporting evidence, never a parallel score, percentage, or weighted component.

### 5.1 Indicators and rubric
The proposed internal indicator library has 10 navigation groups and 54 subindicators. Common indicators describe observable everyday behaviors. Special/contextual needs are documented through Individual Development Note (IDN), not converted into diagnostic indicators.

Internal age groups:
- A: 3 to under 4 years;
- B1: 4 to under 5 years;
- B2: 5–6 years.

These are internal TAMS groupings, not official normative standards. Children under 3 need a separate developmental pathway.

Proposed rubric: P1 Mulai Muncul, P2 Berkembang, P3 Berkembang Mandiri, P4 Berkembang Konsisten, BT Belum Teramati, TA Tidak Relevan Saat Ini. Validate the rubric and evidence sufficiency rules through teacher pilot.

### 5.2 Teacher workload safeguards
No daily anecdotal-note requirement, no minimum note count, and no inference that missing notes mean no development. Reminders must be deferrable and non-punitive. Deterministic narrative generation must not invent facts. Support Quick Note, Guided Note, and Custom Note. Batch entry must not copy behavior across children without individual evidence. Urgent safety/child-protection events use a separate immediate workflow.

### 5.3 Access boundaries
- Teacher scope is limited to active learning groups for which they are responsible.
- homeroomTeacherId may support MVP if it accurately represents actual responsibility.
- Guardian-child relationship must be verified from an authoritative source; client-supplied studentId is not proof.
- Parents submit factual home observations and view explicitly published reports for verified linked children.
- Principal reads/monitors authorized data; IDN/safeguarding access is separately restricted and audited.
- Administrator has no default access to developmental narratives/IDN.
- SUPER_ADMIN is denied all student developmental content.

Published report snapshots should be immutable. Corrections require a new version and auditable republication; detailed workflow remains unresolved.

## 6. DMS
DMS is a shared document capability. Candidate integration uses personal Google Drive with drive.file scope. Before production validate consent, ownership, server-side refresh-token encryption, quota, idempotency/reconciliation, recovery, export, retention, and deletion. Consumer Drive must not be assumed equivalent to Workspace Shared Drives.

## 7. Identity, authorization, and isolation
Authentication proves account identity; membership authorizes access to an instance. School Access Key is instance-specific, one-time, expiring, revocable, and audited. Redemption does not grant Administrator role. All operational data access goes through server APIs; browser direct access to operational Firestore is denied. Authorization checks role/permission plus instance and record scope.

## 8. Security
Required controls: server-side authorization, per-instance isolation, least privilege, audit for sensitive actions, secret/token protection, rate limits, backup/restore, export/deletion procedures, and incident response. No real student data in development before applicable gates pass.

## 9. Technology direction
The v2.4 baseline records React, Node.js, Cloud Run Starter Tier, Firestore, Firebase Authentication, and Google Drive drive.file. This stack is not automatically validated. Phase 0 must verify token behavior, quotas, server-only access, cost, backup/restore, and load.

## 10. Non-goals
No AI runtime, no shared operational database across institutions, no automated diagnosis, no parent-controlled grading, and no production-readiness claims based on mock/localStorage/in-memory prototypes.

## 11. Architecture gates
Phase 0 → O-13 → identity/membership/RBAC contract → Shared Core persistence/API → Curriculum Intelligence → PAUD Engine → Academic Reporting/SDP pilot → reporting/security hardening → SD/SMP/SMA engines.
