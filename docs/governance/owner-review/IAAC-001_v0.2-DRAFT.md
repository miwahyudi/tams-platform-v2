# `IAAC-001` — Identity & Authorization Contract

## 1. Document Metadata & Draft Status

| Field | Value |
|---|---|
| **Contract ID** | `IAAC-001` |
| **Version** | `0.2-DRAFT (Rev 5)` *(aligned with §13 Change History; document revision ID only, not governance approval)* |
| **Document Status** | `DRAFT SPECIFICATION — CORRECTED, PENDING OWNER REVIEW` |
| **Repository Reference** | `miwahyudi/tams-platform-v2` (`main` @ `c19351500aecfd7bcfa88c562b36689b478abe32`) |
| **Repository Location** | `docs/governance/owner-review/IAAC-001_v0.2-DRAFT.md` *(original pre-integration source: non-repository Stage 2C review artifact directory)* |
| **Runtime Status** | `NOT IMPLEMENTED / NOT VERIFIED` |
| **Last Updated** | 2026-12-26 |

> **Governance Notice:** This document is a draft technical specification (Stage 2C.3.3 correction output) prepared for independent review and Project Owner review. It is **not** an Owner-approved contract, does **not** approve Governance v2.5, does **not** resolve open Owner decisions (`G0-01B.1`, `G0-01B.2`, `G0-01B.3`, `O-10`, `O-13`, `U25-004`, `U25-006`), and does **not** authorize Phase 0B, Phase 1, coding, schema changes, deployments, or real student data use.

## 2. Purpose & Scope

Defines the identity model, institutional tenant isolation, four-layer server-side authorization model, external Parent/Guardian identity separation, Parent Portal access boundaries, and the non-waivable `SUPER_ADMIN` prohibition against accessing student, Parent Linking, developmental, or academic data.

## 3. Authority References

1. **Governance v2.4** (historical approved baseline): `D-19`, `D-25`, `D-29`, `D-32`, `D-40`, `D-44`–`D-47`.
2. **`TAMS-GOV-U25-003 v1.1`** (Controlled Reconstruction — Owner-approved decisions): `F-01`, `B-01`, `B-02`, `C-03`.
3. **Companion Drafts:** `VBAC-001 v0.2-DRAFT (Rev 3)`, `LAC-001 v0.2-DRAFT`.
4. **Open Dependencies (NOT resolved here):** `G0-01B.1`, `G0-01B.2`, `G0-01B.3`, `O-10`, `O-13`, `U25-004`, `U25-006`.

## 4. Definitions & Terminology

- **Principal Identity (`uid`):** Immutable Firebase Authentication UID representing an authenticated account.
- **Verified Email:** An account attribute (`emailVerified = true`), **never** the primary identity key.
- **Staff Role:** Official institutional or platform role (`SUPER_ADMIN`, `ADMINISTRATOR`, `KEPALA_SEKOLAH`, `GURU`). **No fifth staff role exists.**
- **External Relationship Identity (`F-01`):** `PARENT / GUARDIAN` identity bound to specific verified child relationship(s); **not** a staff role.
- **Tenant *(One NPSN = One Institution = One Tenant)*:** Working logical security boundary representing **one institution identified externally by its unique NPSN** (`1 NPSN = 1 institution = 1 tenant`). The **external NPSN** is distinct from the **internal stable `tenantId`** used for server-side binding and authorization. **Education level is NOT tenant identity** and does not define or split tenant identity. Strict **institutional tenant isolation** is required so one tenant can never access, modify, or infer the existence of another tenant's data. *(Final physical vs. logical database isolation topology remains **unresolved under `O-13`** — see §12. This definition does **not** resolve `O-13`.)*
- **Authorization Layer:** One of four sequentially evaluated server-side gates (`Authentication Identity`, `Institutional Authorization`, `External Relationship Identity`, `Resource Authorization`).

## 5. Normative Requirements

Normative keywords: **`MUST` / `MUST NOT`** = mandatory; **`SHOULD`** = recommendation; **`MAY`** = optional.

- **`IAAC-R01` (Primary Identity — `MUST`):** Firebase `uid` **MUST** be the primary account identity key. Verified email **MUST** be treated as an account attribute, **MUST NOT** substitute for `uid`, and **MUST NOT** be used to silently merge accounts.
- **`IAAC-R02` (Authentication Baseline — `MUST`):** Authentication **MUST** follow `D-25` (Google Sign-In baseline). `emailVerified = true` **MUST** be enforced for Parent Linking redemption and Parent Portal access. Authentication alone **MUST NOT** grant authorization.
- **`IAAC-R03` (Four-Layer Server-Side Authorization — `MUST`):** Every protected request **MUST** pass all four server-side authorization layers in order, without collapsing layers:
  1. **Authentication Identity:** Verify valid Firebase ID token signature/expiry/audience, `emailVerified` where required, and account status (`ACTIVE` required; `SUSPENDED` blocks all access per `C-03`). *(Note: `sessions_valid_after` revocation check is a **technical dependency pending `G0-01B.3`** — see §12, NOT an approved normative requirement here.)*
  2. **Institutional Authorization:** Resolve the internal stable **`tenantId`** (mapped to the institution's external NPSN; `1 NPSN = 1 institution = 1 tenant`) server-side from authoritative membership or invitation binding. Enforce strict tenant isolation across institutions (`SEC-01A`). *(Physical vs. logical database isolation topology remains unresolved under `O-13`.)*
  3. **External Relationship Identity:** For Parent/Guardian requests, verify external relationship identity (`F-01`, **not** a fifth staff role) and confirm exact `(institutionId, uid, studentId)` binding with `PARENT_LINK_STATUS = ACTIVE`. For staff requests, verify official staff role (`ADMINISTRATOR` sole authority for Parent Linking).
  4. **Resource Authorization:** Enforce exact record-level scope and visibility rules: published resources only for `PARENT`; assigned learning groups only for `GURU`; **administrative/structural information** (e.g., institutional profile, enrollment master metadata, report-completion counts) only for `ADMINISTRATOR` — **no** academic narratives, IDN, or safeguarding data unless separately authorized under an approved governance decision (`U25-004`, `U25-006`).
- **`IAAC-R04` (Server-Side Authority & Untrusted Client Identifiers — `MUST NOT`):** Client-supplied `studentId`, `institutionId`, `tenantId`, `role`, or equivalent identifiers **MUST NOT** establish or override authorization. Every request **MUST** re-verify authorization server-side.
- **`IAAC-R05` (Account & Parent Link State Independence — `MUST`):** Account state (`ACTIVE`, `SUSPENDED`) and `PARENT_LINK_STATUS` (`PENDING_VERIFICATION`, `ACTIVE`, `SUSPENDED`, `REVOKED`, `REJECTED`) **MUST** remain independent (`C-03`). Suspending an account **MUST** block all account access while preserving valid `ACTIVE` link states. Recovering an account **MUST NOT** automatically restore a separately `SUSPENDED` link.
- **`IAAC-R06` (Parent Portal Access Boundaries — `MUST` / `MUST NOT`):** `PARENT / GUARDIAN` **MUST** access only children with `PARENT_LINK_STATUS = ACTIVE` and only explicitly **published** resources. `PARENT / GUARDIAN` **MUST NOT** access drafts, internal notes, IDN, other children's data, or Parent Linking admin functions. Parent contributions **MUST** remain supporting evidence only (never weighted scores). `PARENT / GUARDIAN` **MUST NOT** self-service revoke a Parent Link via the portal.
- **`IAAC-R07` (`SUPER_ADMIN` Academic-Data Prohibition — `MUST NOT`):** Per `D-44`–`D-47`, `SUPER_ADMIN` **MUST NOT** access student, Parent Linking, developmental, or academic data through: direct read or search; download or export; modification; maintenance endpoints; backup or restore workflows; indirect service paths; or reports/counts exposing academic content or record existence.
- **`IAAC-R08` (Sole Parent Linking Authority — `MUST NOT`):** `TEACHER` (`GURU`) and `KEPALA_SEKOLAH` **MUST NOT** validate, approve, co-approve, suspend, revoke, or reinstate Parent–Child links. `ADMINISTRATOR` is the sole institutional authority for Parent Linking decisions.
- **`IAAC-R09` (Fail-Closed Authorization — `MUST`):** Whenever authoritative account, membership, tenant, or Parent Link state cannot be read or verified, the server **MUST** fail closed and deny the protected request without leaking record existence.

### Technical Recommendations (`SHOULD`)

- **`IAAC-REC-01` (`SHOULD`):** Where HTTP APIs are used, map denials to indistinguishable non-oracle status codes (e.g., `403`/`404`) for missing vs. unauthorized resources. *(Status-code mappings are implementation recommendations only, pending runtime validation.)*
- **`IAAC-REC-02` (`SHOULD`):** Clear in-memory client state immediately on sign-out, revocation, or context switch; never store sensitive student PII in `localStorage`.

## 6. State & Transition Reference

Canonical enums and permitted/disallowed transitions are defined normatively in **`LAC-001 v0.2-DRAFT` §6**. `IAAC-001` consumes:
- Account: `ACTIVE`, `SUSPENDED` *(authority for Account suspension/restoration **remains unresolved pending `O-13`** — see §12)*.
- Parent Link: `PENDING_VERIFICATION`, `ACTIVE`, `SUSPENDED`, `REVOKED`, `REJECTED`.

## 7. Authorization & Responsibility Matrix

| Capability / Resource | `SUPER_ADMIN` | `ADMINISTRATOR` | `KEPALA_SEKOLAH` | `GURU` | `PARENT` (`F-01`) |
|---|---|---|---|---|---|
| Parent Link Admin (`SCR-ADM-005`) | **DENY** | **ALLOW** (sole authority) | **DENY** | **DENY** | **DENY** |
| Published Child Resources | **DENY** (all paths) | **DENY** *(narrative/IDN; broader access `UNRESOLVED` pending `U25-004` / `U25-006`)* | **UNRESOLVED** *(`G0-01B.1` / `U25-006`)* | Assigned group only | **ALLOW** (`ACTIVE` link only) |
| Drafts & Internal Notes | **DENY** | **DENY** *(broader access `UNRESOLVED` pending `U25-006`)* | **UNRESOLVED** *(`U25-006`)* | Assigned draft only | **DENY** |
| IDN / Safeguarding | **DENY** | **DENY** *(broader access `UNRESOLVED` pending `U25-004`)* | **UNRESOLVED** *(`U25-004`)* | **UNRESOLVED** *(`U25-004`)* | **DENY** |
| Self-Service Link Revocation | N/A | N/A | N/A | N/A | **DENY** |
| Account `ACTIVE ↔ SUSPENDED` | **UNRESOLVED (`O-13`)** | **UNRESOLVED (`O-13`)** | **DENY** | **DENY** | **DENY** |
| Operational maintenance *(without academic content)* | **UNRESOLVED (`O-13`)** | **ALLOW** (within institutional config scope; no academic content) | **UNRESOLVED (`G0-01B.1`)** | **DENY** | **DENY** |
| Reading / searching student & academic records | **DENY** (`D-44`–`D-47`) | **Administrative/structural information only** (enrollment master metadata & report-completion counts); **DENY** academic narratives, IDN, and safeguarding data *(any broader access `UNRESOLVED` pending `U25-004` / `U25-006`)* | **UNRESOLVED** *(`G0-01B.1` / `U25-006`)* | Assigned group only | **ALLOW** (`ACTIVE` link; published only) |
| Exporting student or academic data | **DENY** (`D-44`–`D-47`) | **UNRESOLVED (`O-10` / `O-13`)** *(no unrestricted export assumed)* | **UNRESOLVED (`O-10` / `U25-006`)** | **DENY** | **DENY** *(own published view only)* |
| Backup and restore operations | **DENY** *(academic data; `D-44`–`D-47`)* | **UNRESOLVED (`O-10` / `O-13`)** *(no unrestricted backup/restore assumed)* | **DENY** | **DENY** | **DENY** |
| Access to sensitive evidence & Parent Linking records | **DENY** (`D-44`–`D-47`) | **ALLOW** (sole authority; **must** be audit-logged per `LAC-R08`) | **DENY** | **DENY** | **DENY** *(MUST NOT access internal evidence, Admin assessment notes, safeguarding/admin records, or another Parent's evidence; own submission status or separately authorized published info only)* |

> **Governance Reminder:** `ADMINISTRATOR` is **not** assumed to hold unrestricted export, backup, restore, or academic-narrative access. `SUPER_ADMIN` remains strictly prohibited from student and academic data across every path (`D-44`–`D-47`).

## 8. Error & Failure Conditions

### 8.1 Normative Authorization & Security Outcomes (`MUST` / `MUST NOT`)

- Unauthorized requests **MUST** be denied.
- **Zero** unauthorized academic, Parent Linking, or personal data **MUST** be returned.
- Cross-tenant, cross-class, and cross-child record existence **MUST NOT** be disclosed.
- Authorization failures **MUST NOT** be bypassable through alternative endpoints, exports, maintenance routes, or indirect service paths.
- System or backend errors **MUST** fail closed and **MUST NOT** result in unauthorized access.

### 8.2 Illustrative HTTP Status-Code Mappings *(Implementation Recommendation — Not Normative)*

| Condition | Recommended HTTP Mapping | Normative Outcome |
|---|---|---|
| Missing, expired, or invalid Firebase ID token | `401` | Denied; zero data returned |
| Unverified email on Parent Linking / Portal | `403` | Denied; no bypass |
| Account status = `SUSPENDED` | `403` / `423` | All access blocked; valid `ACTIVE` link preserved (`C-03`) |
| Cross-tenant / tampered `institutionId` or `studentId` | `403` / `404` | Denied; existence not disclosed |
| `SUPER_ADMIN` academic/link/maintenance request | `403` / `404` | Denied; existence not disclosed; logged |
| Non-`ACTIVE` Parent Link access attempt | `403` / `404` | Denied; zero student data returned |
| Unauthorized role (`GURU` / `KEPALA_SEKOLAH` on Parent Link admin) | `403` | Denied; logged |
| Authz state unreadable | `503` | Fail closed; zero data returned |

*(HTTP status-code mappings are technical assumptions pending implementation validation and do **not** constitute proof of runtime security.)*

## 9. Security & Privacy Constraints

No client-trusted role, tenant, or student claims; no PII, tokens, or secrets in logs or error responses; strict tenant isolation per installation; no `SUPER_ADMIN` backdoor via maintenance, backup, or indirect service calls; no real student data authorized.

## 10. Testable Invariants

- `INV-IAAC-01`: Zero requests from `Account = SUSPENDED` succeed on data or stateless endpoints.
- `INV-IAAC-02`: Zero `SUPER_ADMIN` requests (direct, search, export, maintenance, backup, indirect) return student, Parent Link, developmental, or academic data or existence oracles.
- `INV-IAAC-03`: Zero `PARENT` requests return data for a `studentId` lacking an `ACTIVE` link bound to `(institutionId, uid, studentId)`.
- `INV-IAAC-04`: Zero silent email-based account merges occur across distinct Firebase `uid` values.

## 11. Acceptance Criteria & Requirement-Level Test Traceability

Every normative requirement `IAAC-R01`–`IAAC-R09` maps to unique, dedicated specification-level test case(s) (aligned with `STAGE_2C_3_TRACEABILITY_AND_VALIDATION_PACK.md` §3). **No test has passed or been executed; zero runtime validation or security verification is claimed.**

| Req ID | Test ID | Preconditions | Authorized Actor | Input / Event | Observable Expected Result | Negative / Failure Scenario | Evidence for PASS / FAIL | Execution Status |
|---|---|---|---|---|---|---|---|---|
| `IAAC-R01` | `TC-I-01` | Two distinct Firebase `uid`s share similar or changed email | `PARENT` | Sign in with each `uid` and query Parent Links | Links remain strictly isolated per `uid`; zero silent email merge | Lookup/merge by email alone → denied, no cross-`uid` data | Unit + API test log | `NOT EXECUTED` |
| `IAAC-R02` | `TC-I-02` | Google token with `emailVerified=false` and valid verified token | `PARENT` | Call invitation redeem and Parent Portal endpoints | Verified token accepted at L1; unverified email denied | Invalid/expired token or `emailVerified=false` → denied | API test log | `NOT EXECUTED` |
| `IAAC-R03` | `TC-I-03` | Inst A & B active; Parent A has `ACTIVE` link to C1 in Inst A | `PARENT` | Execute request passing L1–L4 for published C1 | Request succeeds; only C1 published data returned | Fail L2 (Inst B), L3 (non-`ACTIVE`), or L4 (C2) → denied *(note: `sessions_valid_after` sub-check excluded pending `G0-01B.3`)* | Layer-by-layer API trace | `NOT EXECUTED` *(`sessions_valid_after` sub-check: `BLOCKED — GOVERNANCE DEPENDENCY`)* |
| `IAAC-R04` | `TC-I-04` | Parent A `ACTIVE` on C1 | `PARENT` | Submit tampered `studentId=C2`, `institutionId=B`, or `role=ADMINISTRATOR` | Server ignores/rejects client overrides; returns zero C2/Inst B data | Any override alters scope or role → FAIL | API negative test log | `NOT EXECUTED` |
| `IAAC-R05` | `TC-I-05A` *(State Invariant)* | Account `ACTIVE`, Link1 `ACTIVE`, Link2 `SUSPENDED` (fixture state) | Test harness / state fixture *(no actor authorized here)* | Apply `Account: ACTIVE → SUSPENDED`, then `SUSPENDED → ACTIVE` | Suspended account blocks all access while preserving valid `ACTIVE` Link1; restored account does **not** auto-restore separately `SUSPENDED` Link2 | Link1 auto-changed or Link2 auto-restored → FAIL | Before/after state snapshot + API denial log | `NOT EXECUTED` |
| `IAAC-R05` | `TC-I-05B` *(Actor Authz)* | Account `ACTIVE` or `SUSPENDED` | **Unresolved — pending `O-13`** *(no actor invented)* | Invoke Account suspension or restoration API | Cannot execute valid authorization assertion until `O-13` defines authorized actor(s) | Any unsupported actor silently granted authority → FAIL | Governance decision record + future API test | `BLOCKED — GOVERNANCE DEPENDENCY` *(`BLOCKED — PENDING O-13`)* |
| `IAAC-R06` | `TC-I-06` | Parent `ACTIVE` on C1; drafts, internal notes, IDN, C2, and internal evidence exist | `PARENT` | Request published C1, draft, internal evidence, Admin note, C2, and self-revoke | Only published C1 (and own submission status if authorized) returned; all others denied | Any internal evidence, draft, IDN, C2, or self-revoke allowed → FAIL | API + UI spec check log | `NOT EXECUTED` |
| `IAAC-R07` | `TC-I-07` | `SUPER_ADMIN` authenticated | `SUPER_ADMIN` | Probe direct read, search, export, maintenance, backup, and indirect count endpoints | All denied with zero academic/Parent Link data and zero existence oracles | Any record, count, or existence hint returned → FAIL | API + audit log | `NOT EXECUTED` |
| `IAAC-R08` | `TC-I-08` | Pending Parent Link exists | `GURU` / `KEPALA_SEKOLAH` | Attempt validate, approve, co-approve, suspend, revoke, or reinstate | All denied; link state unchanged | Any non-`ADMINISTRATOR` mutation succeeds → FAIL | API + state log | `NOT EXECUTED` |
| `IAAC-R09` | `TC-I-09` | Simulated authz-store read failure | `PARENT` / `ADMINISTRATOR` | Call protected endpoint during outage | Request fails closed and returns zero data | Any fallback allow or cached privileged bypass → FAIL | Fault-injection test log | `NOT EXECUTED` |

## 12. Dependencies & Unresolved Items

### 12.1 Open Governance Decisions *(NOT Resolved by This Contract)*

| ID | Description | Status |
|---|---|---|
| **`G0-01B.1`** | `KEPALA_SEKOLAH` role boundary vs. delegated `ADMINISTRATOR` permission | `OPEN — PENDING OWNER DECISION` |
| **`G0-01B.2`** | School Access Key adoption vs. deferral | `OPEN — PENDING OWNER DECISION` |
| **`G0-01B.3`** | `sessions_valid_after` app-level revocation verification *(technical dependency — NOT an approved normative requirement in `IAAC-R03`)* | `OPEN — TECHNICAL DEPENDENCY / G0-01B.3` |
| **`O-10`** | UU PDP legal retention, export, backup, and deletion compliance | `OPEN — PENDING OWNER DECISION` |
| **`O-13`** | Control plane, **physical vs. logical tenant isolation topology**, export/backup authority, and **`Account` suspension/restoration authority** | `OPEN — PENDING OWNER DECISION` |
| **`U25-004`** | IDN / safeguarding permissions & workflow | `OPEN — PENDING OWNER DECISION` |
| **`U25-006`** | Report publication & Principal review authority | `OPEN — PENDING OWNER DECISION` |

### 12.2 Unapproved Technical Considerations & Assumptions *(Not Governance Decisions)*

- **Physical vs. logical database isolation topology:** This contract mandates institutional tenant isolation as a security outcome, **without** mandating one separate physical operational database per tenant. Final topology requires resolution under **`O-13`**.
- **Consumer Gmail alias normalization:** Dot/plus email alias normalization is an **unapproved technical consideration only** (not a formal governance decision ID). It **must not** be enabled or allowed to weaken exact verified-email matching or Firebase `uid` primary identity controls.
- **HTTP status-code mappings:** Listed in §8.2 as implementation recommendations pending runtime validation.

## 13. Change History

| Version | Date | Summary |
|---|---|---|
| `0.1-DRAFT` | 2026-12-26 | Stage 2C.2 initial draft. |
| `0.2-DRAFT` | 2026-12-26 | Stage 2C.3 controlled correction: resolved `DEF-I01`, `DEF-I02`, `DEF-I03`; marked `KEPALA_SEKOLAH` & `Account` suspension/restoration authority unresolved. |
| `0.2-DRAFT (Rev 2)` | 2026-12-26 | Applied Comments 1–4: (1) decoupled tenant isolation outcome from physical DB topology pending `O-13`; (2) removed `G0-01B.4` from formal governance register and moved Gmail normalization to unapproved technical considerations; (3) decomposed `ADMINISTRATOR` maintenance/export/backup/evidence permissions into 5 explicit rows; (4) separated normative security outcomes from illustrative HTTP status-code mappings. |
| `0.2-DRAFT (Rev 3)` | 2026-12-26 | Applied Comments 5–8: (5) clarified strict `PARENT` denial for internal evidence, Admin notes, safeguarding records, and other Parents' evidence; (6) removed undefined term `default ADMINISTRATOR` and standardized administrative/structural vs. academic/IDN terminology; (7) aligned §1 version metadata with §13 (`0.2-DRAFT (Rev 3)`); (8) embedded full requirement-level `IAAC-R01`–`R09` acceptance & test traceability table in §11 (`NOT EXECUTED`). |
| `0.2-DRAFT (Rev 4)` | 2026-12-26 | Applied targeted corrections `IAAC-F09`–`IAAC-F12`: (`F09`) removed ambiguous `default` phrasing in §7 authorization decisions; (`F10`) split `TC-I-05` into `TC-I-05A` (state invariant, `NOT EXECUTED`) and `TC-I-05B` (actor authz, `BLOCKED — PENDING O-13`); (`F11`) labeled tenant definition a working logical tenant definition with final provisioning & topology unresolved under `O-13`; (`F12`) added explicit `Execution Status` column (`NOT EXECUTED` / `BLOCKED — GOVERNANCE DEPENDENCY`) to every test row. |
| `0.2-DRAFT (Rev 5)` | 2026-12-27 | Applied PR #1 Owner Review corrections: (`F-01`) updated §4 tenant definition and §5 `IAAC-R03` L2 to establish `1 NPSN = 1 institution = 1 tenant`, distinct external NPSN vs. internal stable `tenantId`, education level is **not** tenant identity, and `O-13` remains open for physical vs. logical DB isolation; (`F-04`) updated §1 location metadata to distinguish repository path from original pre-integration non-repository source. |
