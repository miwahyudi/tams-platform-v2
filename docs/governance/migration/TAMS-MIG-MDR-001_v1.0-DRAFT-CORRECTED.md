# TAMS Legacy Migration Decision Register
**Document ID:** TAMS-MIG-MDR-001 | **Version:** 1.0-DRAFT-CORRECTED | **Status:** DRAFT — OWNER REVIEW  
**Mode:** DOCUMENTATION ONLY  
**Legacy source:** `miwahyudi/tams-school-management` @ `47f747b84c33e4ad94bcb42a349881ae0f9edc28`  
**Target:** `miwahyudi/tams-platform-v2` | Stage 2C branch: `documentation/stage-2c-contracts` @ `6a255b6bb62c6b4786083da3958e109cb935279f` | **Prepared:** 2026-12-27

> This register records proposed technical dispositions only. No item authorizes implementation, schema/config changes, deployment, Phase 0B, Phase 1, real student data use, or PR merge. No item is marked APPROVED.

## 1. Status vocabulary

`PROPOSED` = technical recommendation; `OWNER REVIEW` = requires Owner decision; `CONDITIONAL` = reuse only after validation; `BLOCKED` = dependency must be resolved; `APPROVED` = only after explicit Owner decision; `REJECTED` = explicitly rejected by Owner.

## 2. Component disposition register

| ID | Component / path | Proposed disposition | Rationale / evidence | Conditions / blocker | Status |
|---|---|---|---|---|---|
| MD-001 | Governance v2.4 source docs | KEEP as historical reference | Legacy audit says exact copies already in target governance docs | Preserve authority hierarchy; no proposal becomes approved governance by interpretation | PROPOSED |
| MD-002 | `src/components/ui/*` | KEEP selectively | UI primitives reported reusable | WCAG 2.2 AA, keyboard/focus, responsive, styling and dependency audit | CONDITIONAL |
| MD-003 | `src/components/shared/*` | KEEP selectively | Shared components reported reusable | Remove PoC/localStorage/role coupling; verify accessibility | CONDITIONAL |
| MD-004 | `src/utils/*` | KEEP selectively | Pure utilities reported potentially reusable | Verify purity, determinism and absence of auth/persistence assumptions | CONDITIONAL |
| MD-005 | Domain types `cp,tp,atp,curriculum,learningGroup,student,teacher` | REFACTOR | Useful concepts, but identity and tenant semantics need correction | UID, NPSN, tenantId and resource scope remain distinct | PROPOSED |
| MD-006 | `src/types/institution.ts`, `src/types/domain.ts` | REFACTOR | NPSN/level fields do not establish stable tenant identity | Map external NPSN to stable internal tenantId; level is not tenant identity; O-13 open | BLOCKED |
| MD-007 | `src/services/*Validation.ts` | REFACTOR | Validation helpers may be reusable | Authoritative validation server-side; tenant scope, authorization, negative tests | CONDITIONAL |
| MD-008 | `tpGeneratorEngine.ts` | REFACTOR | Potentially reusable domain/generation logic | Deterministic, non-AI, repeatable, domain-correct and server-authorized | CONDITIONAL |
| MD-009 | `server/xlsxService.ts` | REFACTOR | Utility potentially useful; current routes include unauthenticated PoC endpoint | Authz, tenant scope, file validation, audit; export rules under O-10 | BLOCKED |
| MD-010 | `server/documentService.ts` | REFACTOR | DOCX/PDF utility potentially reusable | Authz, tenant scope, minimization, audit and deterministic tests | CONDITIONAL |
| MD-011 | `server/driveProxy.ts` | REFACTOR conditionally | Drive proxy is PoC | No implementation before its separate Drive gate | BLOCKED |
| MD-012 | `src/lib/firebase.ts` | REFACTOR | Client init is not authorization authority | Client authentication only; remove PoC probes; no client-trusted role/tenant/student claims | PROPOSED |
| MD-013 | `server/auth.ts` | REPLACE | Email-keyed POC map, hardcoded admin, unknown-user GURU fallback, incomplete auth layers | UID-primary identity, authoritative membership, tenant resolution, fail-closed checks; O-13 and G0-01B.3 remain open | BLOCKED |
| MD-014 | `server/o13Prototype.ts` | REPLACE | In-memory registry, maps and audit array are prototype-only | Rebuild only after O-13 architecture selection; TC-I-05B blocked | BLOCKED |
| MD-015 | `server.ts` | REPLACE | Six PoC routes lack `requireVerifiedAuth` at lines 158,176,201,216,229,235 | Route inventory, authn/authz, tenant scope, fail-closed behavior, audit | BLOCKED |
| MD-016 | `firestore.rules` | REPLACE | Global default-deny exists, but explicit PoC collections allow verified-user direct client access | Replace PoC operational rules with approved server-only access model; test all paths | BLOCKED |
| MD-017 | 44 total text hits across 13 frontend files; 25 active operations (11 reads, 13 writes, 1 delete) across 11 active files (10 files under `src/services/` plus `src/components/PocWorkbench.tsx`); 16 guards and 3 comments; 10 persistence areas | DROP from production persistence | Independent source count: 44 total text hits across 13 frontend files; 25 active operations (11 reads, 13 writes, 1 delete) across 11 active files (10 files under `src/services/` plus `src/components/PocWorkbench.tsx`); 10 persistence areas; 16 guards and 3 comments. Under `documentProcessing/`, `documentImportRepository.ts` is active and `documentBinaryStore.ts:3` is comment-only. Three comments are non-operative references. | Remove localStorage as operational persistence; replace only under an approved server-side persistence architecture. Do not treat 44 text hits as 44 active operations. | PROPOSED |
| MD-018 | `src/mocks/tamsMockData.ts` | DROP from production bundle | Mock scaffolding | Synthetic fixtures may exist only in isolated tests | PROPOSED |
| MD-019 | `PocWorkbench.tsx`, `GovernanceViewer.tsx` | DROP from production product | PoC workbench/viewer, not production workflows | Retain only if separately approved internal-tool requirement | PROPOSED |
| MD-020 | `server/quotaSimulator.ts`, `scripts/run-*.ts` | DROP from runtime; archive selected evidence | Simulation/probe tools are not product functionality | Replace with reproducible formal test suites where needed | PROPOSED |
| MD-021 | `tesseract.js` | DROP / DEFER | OCR dependency unvalidated; legacy audit flags risk under U25-009 | No OCR feature/dependency before separate need and security/performance review | BLOCKED |
| MD-022 | Parent Linking capability | BUILD against Stage 2C contracts; no legacy port | Legacy audit found no Parent Linking implementation | Follow IAAC/VBAC/LAC; applicable governance gates must be resolved | BLOCKED |
| MD-023 | Target `README.md:20` @ `6a255b6bb62c6b4786083da3958e109cb935279f` tenant/education-level statement | OWNER GOVERNANCE RECONCILIATION; no direct README revision yet | README and v2.4/D25-003 state one installation serves one institution and one education level; IAAC Rev 5 §4 (DRAFT) defines `1 NPSN = 1 institution = 1 tenant` and education level is not tenant identity | IAAC Rev 5 is not Owner-approved and does not automatically supersede v2.4/D25-003. Owner must resolve document authority/hierarchy before README changes. O-13 physical/logical topology remains OPEN. | OWNER REVIEW |

## 3. Evidence closure corrections and verification notes

Four evidence-precision corrections were checked against the source revisions: (1) localStorage count: 44 total text hits across 13 frontend files, 25 active operations (11 reads, 13 writes, 1 delete) across 11 active files (10 files under `src/services/` plus `src/components/PocWorkbench.tsx`), 10 persistence areas, 16 guards, and 3 comments (`documentBinaryStore.ts:3` is comment-only; `documentImportRepository.ts` is active); (2) editable NPSN field at `src/modules/institution/components/InstitutionProfileForm.tsx:228-234`; (3) unknown-account fallback at `server/auth.ts:94-97`, explicitly `GURU` at line 95 and `PENDING` at line 96; and (4) `README.md:20` @ `6a255b6bb62c6b4786083da3958e109cb935279f` is confirmed, and the conflict between v2.4/D25-003 and IAAC Rev 5 DRAFT remains a governance issue, not a resolved documentation correction.

These four evidence-precision items are closed. This does not approve any of the 23 proposed decisions, close any governance dependency, or authorize repository changes. Other component findings retain their earlier audit provenance and have not all been independently re-audited in this pass.

## 4. Mandatory controls before implementation

1. Exact source path, audited commit and line evidence for each component; aggregate findings must be expanded before porting/deletion.
2. Trace every decision to IAAC/VBAC/LAC requirements and Stage 2C test IDs.
3. Keep NPSN external, tenantId internal and stable; education level does not define tenant identity.
4. No client-supplied role, tenant, institution or student ID may authorize access.
5. No production localStorage, process-memory Map/array, or mock persistence.
6. SUPER_ADMIN remains barred from student, Parent Linking, developmental and academic data across direct and indirect paths.
7. Parent Linking must follow the Stage 2C contracts; do not infer legacy behavior.
8. Preserve all eight open governance items; do not close them through technical interpretation.
9. Stage 2C runtime remains 0/31; proposed MIG-T tests have not been executed (0/11).
10. Owner approval of this register is separate from PR merge and implementation authorization.

## 5. Open governance dependencies

| ID | Status | Must not assume |
|---|---|---|
| G0-01B.1 | OPEN | No inferred KEPALA_SEKOLAH delegation |
| G0-01B.2 | OPEN | No assumed School Access Key adoption |
| G0-01B.3 | OPEN | `sessions_valid_after` is a technical dependency, not approved normative requirement |
| O-10 | OPEN | No final legal conclusion on retention/export/backup/legal hold/deletion |
| O-13 | OPEN | No selected topology or Account suspension/restoration authority |
| U25-004 | OPEN | No IDN/safeguarding workflow inferred |
| U25-006 | OPEN | No report publication/Principal review authority inferred |
| ACTIVE → SUSPENDED persistence failure | OPEN | No out-of-band restriction behavior invented |

The seven approved audit categories remain closed and unchanged.

## 6. Owner decision record

| Field | Value |
|---|---|
| Owner decision | PENDING |
| Decision date | NOT RECORDED |
| Approved items | NONE |
| Rejected items | NONE |
| Conditions/amendments | PENDING OWNER REVIEW |
| Implementation authorization | NOT GRANTED |
| PR merge authorization | NOT GRANTED BY THIS REGISTER |

**Draft conclusion:** selective clean rebuild is the proposed technical direction. This register is not an implementation order.
