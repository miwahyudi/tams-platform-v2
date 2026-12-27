# TAMS Legacy-to-TAMS v2 Traceability Matrix
**Document ID:** TAMS-MIG-TRM-001 | **Version:** 1.0-DRAFT-CORRECTED | **Status:** DRAFT — OWNER REVIEW  
**Mode:** DOCUMENTATION ONLY  
**Legacy source:** `miwahyudi/tams-school-management` @ `47f747b84c33e4ad94bcb42a349881ae0f9edc28`  
**Target:** `miwahyudi/tams-platform-v2` | Stage 2C branch: `documentation/stage-2c-contracts` @ `6a255b6bb62c6b4786083da3958e109cb935279f`  
**Prepared:** 2026-12-27

> This is a migration analysis document, not an implementation order. It does not approve code/schema/config changes, deployment, Phase 0B, Phase 1, real student data use, or PR merge. `KEEP / REFACTOR / REPLACE / DROP` remain proposed technical dispositions. All eight Stage 2C open items remain open.

## 1. Target contract baseline

| Contract | Requirements | Existing tests |
|---|---|---|
| IAAC-001 Rev 5 | IAAC-R01–R09 | TC-I-01–09, including TC-I-05A and blocked TC-I-05B |
| VBAC-001 Rev 3 | VBAC-R01–R09 | TC-V-01–10 |
| LAC-001 | LAC-R01–R09 | TC-L-01–11 |
| Stage 2C Pack | 27 normative requirements | 31 unique test IDs; runtime execution 0/31 |

**Tenant invariant:** `1 NPSN = 1 institution = 1 tenant (per IAAC-001 Rev 5 §4 DRAFT; pending Owner reconciliation with Governance v2.4/D25-003).` NPSN is external institutional identity; `tenantId` is a distinct stable internal identifier. Education level is not tenant identity. Physical vs. logical isolation and control-plane design remain open under O-13. This qualification preserves the unresolved authority conflict and does not declare either document superior or approved.

## 2. Traceability matrix

Evidence labels: **S** = source inspected at audited commit; **A** = finding from supplied legacy audit report; **T** = target documentation inspected. A proposed `MIG-T-*` ID is not part of the 31 Stage 2C tests and has not been executed.

| ID | Legacy finding / evidence | Target requirement(s) | Existing test(s) | Proposed migration test | Proposed disposition | Dependency / qualification |
|---|---|---|---|---|---|---|
| TR-001 | `server/auth.ts:50-60` Gmail alias/dot normalization (**S**) | IAAC-R01, R04 | TC-I-01, I-04 | MIG-T-04 | REPLACE | UID primary; email is attribute |
| TR-002 | `server/auth.ts:63-65` in-memory `POC_ACCOUNTS` keyed by email (**S**) | IAAC-R01, R03, R09 | TC-I-01, I-03, I-09 | MIG-T-02, T-04 | REPLACE | Replace with authoritative membership |
| TR-003 | `server/auth.ts:94-97` unknown verified email defaults to GURU/PENDING (**S**; role at line 95, status at line 96) | IAAC-R03, R08, R09 | TC-I-03, I-08, I-09 | MIG-T-04, T-06 | REPLACE | Fail closed; no implicit role |
| TR-004 | `server/auth.ts:6-7, 93-97` incomplete role/membership resolution (**S**; lines 6–7: `TamsRole` and `AccountStatus` type definitions; lines 93–97: email-keyed account lookup and fallback resolution with `GURU` at line 95 and `PENDING` at line 96 — these definitions do not establish authoritative institutional membership or complete authorization enforcement) | IAAC-R03, R04, R06, R08 | TC-I-03, I-04, I-06, I-08 | MIG-T-04, T-05 | REPLACE | Implement four distinct auth layers |
| TR-005 | `server/auth.ts:172-179` SUPER_ADMIN denial is helper logic, not demonstrated enforcement across routes (**S/A**) | IAAC-R07 | TC-I-07 | MIG-T-06 | REPLACE | Test indirect, export, maintenance, backup paths |
| TR-006 | `server/auth.ts:62-65` hardcoded administrator bootstrap entry (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | REPLACE | O-13 governs replacement of static admin configuration |
| TR-007 | `server/o13Prototype.ts:20-35` tenant record has tenantId/level but no NPSN binding in shown record (**S**) | IAAC-R03, R04 | TC-I-03, I-04 | MIG-T-05, T-07 | REPLACE | O-13 open; maintain NPSN/tenantId distinction |
| TR-008 | `server/o13Prototype.ts:71-77` in-process Maps and audit array (**S**) | IAAC-R03, R09; LAC-R06, R07, R09 | TC-I-03, I-09; TC-L-06, L-07, L-10, L-11 | MIG-T-02 | REPLACE | Explicitly prototype-only persistence |
| TR-009 | `server/o13Prototype.ts:91-122` actor resolution by email index and in-memory records (**S**) | IAAC-R01, R03, R04, R09 | TC-I-01, I-03, I-04, I-09 | MIG-T-04, T-05 | REPLACE | UID and server-side tenant membership |
| TR-010 | `src/types/institution.ts:14-17` NPSN and level profile fields; no tenant binding in type (**S**) | IAAC-R03, R04 | TC-I-03, I-04 | MIG-T-07 | REFACTOR | Separate external NPSN from stable tenantId |
| TR-011 | `src/types/domain.ts` InstitutionProfile includes NPSN/level without tenant identity contract (**S**) | IAAC-R03, R04 | TC-I-03, I-04 | MIG-T-07 | REFACTOR | Reconcile type semantics before reuse |
| TR-012 | `src/modules/institution/components/InstitutionProfileForm.tsx:228-234` editable numeric NPSN field (**S**) | IAAC-R03, R04 | TC-I-03, I-04 | MIG-T-07 | REFACTOR | Editable NPSN form value is not tenantId; keep external NPSN distinct from immutable stable tenantId |
| TR-013 | No Parent Linking invitation/verification implementation found (**A**) | VBAC-R01–R09 | TC-V-01–10 | MIG-T-08 | BUILD | Implement only from approved contracts |
| TR-014 | No canonical Parent Link lifecycle/account-link independence found (**A**) | IAAC-R05; LAC-R01–R05 | TC-I-05A/B; TC-L-01–05 | MIG-T-08 | BUILD | TC-I-05B blocked by O-13 |
| TR-015 | No seven-category Parent Linking audit implementation found (**A**) | LAC-R06, R07 | TC-L-06, L-07 | MIG-T-09 | BUILD | Seven categories remain approved/closed |
| TR-016 | No sensitive-evidence access logging with required fields found (**A**) | LAC-R08 | TC-L-08 | MIG-T-09 | BUILD | No evidence content in audit event |
| TR-017 | No retention/legal hold/secure deletion implementation found (**A**) | LAC-R09 | TC-L-09 | MIG-T-10 | BUILD | O-10 legal validation open |
| TR-018 | `server.ts:158` `/api/poc/xlsx/template` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | REPLACE | Rebuild or retire PoC route |
| TR-019 | `server.ts:176` `/api/poc/xlsx/validate` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | REPLACE | Add authz, tenant scope, audit |
| TR-020 | `server.ts:201` `/api/poc/documents/docx` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | REPLACE | No auth bypass in document generation |
| TR-021 | `server.ts:216` `/api/poc/documents/pdf` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | REPLACE | No auth bypass in document generation |
| TR-022 | `server.ts:229` `/api/poc/quota/simulate` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | DROP | PoC-only simulator |
| TR-023 | `server.ts:235` `/api/poc/o13/validate` lacks auth middleware (**S**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-04 | DROP | Not production O-13 control plane |
| TR-024 | `firestore.rules`: global default deny, but explicit PoC collections allow verified-user direct client access (**S**) | IAAC-R03, R04, R09 | TC-I-03, I-04, I-09 | MIG-T-03 | REPLACE | Do not claim all Firestore paths are open; replace PoC rules for operational data |
| TR-025 | 44 total text hits across 13 frontend files; 25 active operations (11 reads, 13 writes, 1 delete) across 11 active files (10 files under `src/services/` plus `src/components/PocWorkbench.tsx`); 16 guards and 3 comments; 10 persistence areas (**S**) | IAAC-R03, R04, R09; LAC-R06, R09 | TC-I-03, I-04, I-09; TC-L-06, L-09 | MIG-T-01 | DROP | `documentBinaryStore.ts:3` is comment-only; `documentImportRepository.ts` is active. Do not treat 44 text hits as 44 active operations. |
| TR-026 | 10 persistence areas: `learningGroup`, `curriculum`, `atp`, `student`, `tp`, `institution`, `knowledgeBase`, `documentProcessing`, `cp`, `teacher` (**S**) | IAAC-R03, R04, R09 | TC-I-03, I-04, I-09 | MIG-T-01 | DROP | 11 active files = 10 files under `src/services/` plus `src/components/PocWorkbench.tsx`. Under `documentProcessing/`, `documentImportRepository.ts` is active and `documentBinaryStore.ts:3` is comment-only. No eleventh persistence area is implied. |
| TR-027 | `src/mocks/tamsMockData.ts` (**A**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-01 | DROP | Synthetic fixtures may exist only in isolated tests |
| TR-028 | `src/components/PocWorkbench.tsx`, `GovernanceViewer.tsx` (**A**) | IAAC-R03, R09 | TC-I-03, I-09 | MIG-T-01 | DROP | PoC UI, not production workflow |
| TR-029 | `src/types/{cp,tp,atp,curriculum,learningGroup,student,teacher,institution}.ts` (**A**) | IAAC-R03, R04, R06 | TC-I-03, I-04, I-06 | MIG-T-07 | REFACTOR | Preserve concepts only after identity/scope correction |
| TR-030 | `src/services/*Validation.ts`, `tpGeneratorEngine.ts` (**A**) | IAAC-R03, R04, R09 | TC-I-03, I-04, I-09 | MIG-T-11 | REFACTOR | Server-side authoritative checks; deterministic non-AI behavior |
| TR-031 | `server/xlsxService.ts`, `documentService.ts`, `driveProxy.ts`, `src/lib/firebase.ts` (**A**) | IAAC-R03, R04, R07, R09; LAC-R06 | TC-I-03, I-04, I-07, I-09; TC-L-06 | MIG-T-04, T-09 | REFACTOR | Drive proxy remains separately gated |
| TR-032 | Target `README.md:20` @ `6a255b6bb62c6b4786083da3958e109cb935279f` and v2.4/D25-003 state one installation serves one institution and one education level; IAAC Rev 5 §4 (DRAFT) defines `1 NPSN = 1 institution = 1 tenant` and says education level is not tenant identity (**T**) | IAAC-R03, R04 | TC-I-03, I-04 | MIG-T-07 | OWNER GOVERNANCE RECONCILIATION | This is an authority/hierarchy conflict, not a confirmed README-only error. IAAC Rev 5 is not Owner-approved; do not revise README or infer supersession until Owner resolves the conflict. O-13 topology remains OPEN. |

## 3. Evidence closure corrections and verification notes

The following evidence-precision items were checked against the cited legacy/target source revisions: (1) localStorage inventory: 44 total text hits across 13 frontend files, consisting of 25 active operations (11 reads, 13 writes, 1 delete) across 11 active files (10 files under `src/services/` plus `src/components/PocWorkbench.tsx`), 10 persistence areas, 16 guards, and 3 comments (`documentBinaryStore.ts:3` is comment-only; `documentImportRepository.ts` is active); (2) TR-012: editable numeric NPSN field at `src/modules/institution/components/InstitutionProfileForm.tsx:228-234`; (3) TR-003 / TR-004: `server/auth.ts:6-7` defines `TamsRole` and `AccountStatus` types, and lines `93-97` perform email-keyed account lookup and fallback resolution (`emailKey` at line 93, `POC_ACCOUNTS.get` fallback at line 94, `role: GURU` at line 95, `status: PENDING` at line 96, closing brace at line 97) — these definitions do not establish authoritative institutional membership or complete authorization enforcement; and (4) TR-032: `README.md:20` @ `6a255b6bb62c6b4786083da3958e109cb935279f` is confirmed, and its conflict with IAAC Rev 5 DRAFT versus Governance v2.4/D25-003 remains an unresolved governance issue.

These evidence-precision items are closed. This does not close any governance dependency, approve any migration disposition, or establish that all 32 rows were independently re-audited in this evidence-closure pass. Rows marked **A** retain their supplied-audit provenance.

## 4. Proposed migration test catalogue

These are proposed IDs only; they are not part of Stage 2C's 31 tests and have not been executed.

| ID | Objective | Minimum evidence |
|---|---|---|
| MIG-T-01 | No operational localStorage/mock persistence | Static scan and runtime persistence inspection |
| MIG-T-02 | No process-memory Map/array as operational persistence | Architecture/code scan plus restart persistence tests |
| MIG-T-03 | Firestore operational access follows approved server-only boundary | Rules tests and direct-browser denial tests |
| MIG-T-04 | All protected APIs enforce authentication and authorization | Complete route inventory and unauthenticated/unauthorized tests |
| MIG-T-05 | Tenant isolation and NPSN-to-tenantId binding | Cross-tenant tests, uniqueness, no existence oracle |
| MIG-T-06 | SUPER_ADMIN restriction on all direct/indirect paths | Read/search/export/maintenance/backup/restore tests |
| MIG-T-07 | NPSN and tenantId distinct; level does not define tenant | Provisioning, uniqueness and stable-ID tests |
| MIG-T-08 | Parent Linking conforms to VBAC/LAC lifecycle | Invitation, identity, evidence, conflict, suspend, revoke, reinstate tests |
| MIG-T-09 | Audit category and sensitive evidence access completeness | Exactly one approved category/event; required fields; success/denied |
| MIG-T-10 | Retention/legal hold/secure deletion | Boundary, legal hold, deletion and backup/export evidence |
| MIG-T-11 | Validation/TP generator determinism and authorization | Repeatability, domain correctness, tenant and role tests |

## 5. Open governance dependencies — unchanged

`G0-01B.1`, `G0-01B.2`, `G0-01B.3`, `O-10`, `O-13`, `U25-004`, `U25-006`, and the `ACTIVE → SUSPENDED` persistence-failure safeguarding question remain OPEN. The seven approved audit categories remain closed. `sessions_valid_after` remains a technical dependency pending G0-01B.3, not an approved normative requirement. `TC-I-05B` remains blocked pending O-13.

## 6. Conclusion

**Proposed direction: selective clean rebuild, not lift-and-shift.** Replace legacy authentication, tenant prototype, PoC API entrypoint and PoC Firestore rules. Drop localStorage operational persistence, mocks and PoC workbenches. Selectively reuse UI primitives, domain concepts and deterministic utilities only after required validation. Build Parent Linking from Stage 2C contracts, not legacy behavior.

**Readiness:** DRAFT — NOT APPROVED FOR IMPLEMENTATION  
**Runtime status:** no migration tests executed (0/11 proposed MIG-T tests); Stage 2C remains 0/31.
