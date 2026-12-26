# Stage 2C.3 — Traceability & Validation Pack (`IAAC-001`, `VBAC-001`, `LAC-001`)

**Document Status:** `DRAFT SPECIFICATION — CORRECTED, PENDING OWNER REVIEW`  
**Repository Baseline:** `miwahyudi/tams-platform-v2` (`main` @ `c19351500aecfd7bcfa88c562b36689b478abe32`)  
**Repository Location:** `docs/governance/owner-review/STAGE_2C_3_TRACEABILITY_AND_VALIDATION_PACK.md` *(original pre-integration source: non-repository Stage 2C review artifact directory)*  
**Runtime / Test Status:** `SPECIFICATION ONLY — 0 TESTS EXECUTED`

---

## 1. Cross-Contract Decision & Concept Traceability Matrix

| Decision / Concept | `IAAC-001 v0.2-DRAFT (Rev 5)` | `VBAC-001 v0.2-DRAFT (Rev 3)` | `LAC-001 v0.2-DRAFT` | Status |
|---|---|---|---|---|
| `D-25` Google Sign-In | `IAAC-R02` | — *(ref: `IAAC-R02`; `VBAC-R04` covers exact invite matching, not Google Sign-In)* | — | Aligned |
| `F-01` Parent external identity | `IAAC-R03` (L3), `R06` | `VBAC-R01` | §7 matrix | Aligned |
| `F-02` / `OP-04` Dashboard/in-app only (no scheduler) | — | `VBAC-R03` (no cron expiry) | `LAC-R05` | Aligned |
| `OP-01` WhatsApp delivery only | — | `VBAC-R06` | — | Aligned |
| `OP-02` Contextual evidence (no scoring) | `IAAC-R06` | `VBAC-R05` | — | Aligned |
| `OP-03` Reinstatement review | — | `VBAC-R09` | `LAC-R04` | Aligned |
| `OP-05` / `C-02` Retention + legal hold + secure deletion | — | — | `LAC-R09` | Aligned |
| `B-01` Email change | `IAAC-R01` | `VBAC-R07` | Invite `REVOKED` | Aligned |
| `B-02` Conflicting claims (no `ESCALATED_REVIEW`) | `IAAC-R06` | `VBAC-R08` | `LAC-R01` | Aligned |
| `C-01` Credible risk (active Link suspend **only**) | — | — | `LAC-R03` | Aligned |
| `C-03` Account suspend keeps valid `ACTIVE` link | `IAAC-R05` | — | `LAC-R02`, `R03` | Aligned |
| Four authorization layers (exact names) | `IAAC-R03` | — | — | Aligned |
| Firebase `uid` & verified email | `IAAC-R01`, `R02` | `VBAC-R01`, `R04` | — | Aligned |
| Tenant isolation (`1 NPSN = 1 institution = 1 tenant`; internal stable `tenantId`) | `IAAC-R03` (L2), `R04` | `VBAC-R02` | — *(note: `LAC-R08` is sensitive evidence access logging, not normative tenant isolation)* | Aligned *(DB topology open under `O-13`)* |
| Invitation uniqueness `(institution, child, intendedAccount)` | — | `VBAC-R02` *(normative source)* | — *(consolidated transition representation in Pack §2)* | Aligned |
| Parent Link & Account lifecycles | §6 ref | §6 ref | `LAC-R01`, §2 | Aligned |
| Seven audit categories (1 per event + `correlation_id`) | — | — | `LAC-R06`, `R07` | Aligned |
| Sensitive evidence access logging (9 fields + `DENIED`) | — | — | `LAC-R08` | Aligned |
| `SUPER_ADMIN` barrier (incl. maint. & indirect) | `IAAC-R07` | §7 | §7 | Aligned |
| `O-10` & `O-13` open dependencies | §12 | §12 | §12 | Open (aligned) |

---

## 2. Unified State-Transition Matrix

> **Audit Rule:** Every event row below uses **exactly one** of the 7 approved categories (`Identity Verification`, `Invitation`, `Evidence`, `Assessment`, `Decision`, `Status Change`, `Notification`). Where one operational action emits multiple events, they are linked by a shared `correlation_id`.

| Entity | From | To | Permitted? | Authorized Actor | Preconditions / Guard | State Side Effects | Audit Event / Single Category *(linked via `correlation_id`)* | Notification | Failure Behavior |
|---|---|---|---|---|---|---|---|---|---|
| **Account** | `ACTIVE` | `SUSPENDED` | **`CONDITIONAL / UNRESOLVED — PENDING O-13`** | **UNRESOLVED (`O-13`)** | Valid grounds *(not governed by `C-01`; production execution NOT yet authorized)* | Blocks all access; valid `ACTIVE` links **preserved (`C-03`)**; enrollment unchanged | (1) `Status Change`; (2) `Notification` | Immediate (if applicable) | Fail closed on auth/audit failure |
| **Account** | `SUSPENDED` | `ACTIVE` | **`CONDITIONAL / UNRESOLVED — PENDING O-13`** | **UNRESOLVED (`O-13`)** | Security resolved *(production execution NOT yet authorized)* | Restores account access; separately `SUSPENDED` links **stay `SUSPENDED`** | (1) `Decision`; (2) `Status Change` | As applicable | Fail closed; no auto-link restore |
| **Parent Link** | *(none)* | `PENDING_VERIFICATION` | YES | System (valid redeem) | Valid `PENDING` invite ≤ 7d; exact verified match; hash valid | Invite → `REDEEMED`; zero child data access | (1) `Identity Verification`; (2) `Invitation`; (3) `Status Change` | In-app pending state | Atomic/fail closed; invite not burned on audit fail |
| **Parent Link** | `PENDING_VERIFICATION` | `ACTIVE` | YES | `ADMINISTRATOR` only | 4 questions passed (`VBAC-R01`); no active `B-02` operational guard *(disputed link stays `PENDING_VERIFICATION` with zero access until resolved)* | Grants published-resource access; enrollment unchanged | (1) `Assessment`; (2) `Decision`; (3) `Status Change`; (4) `Notification` | Email / optional WA (`OP-01`) | Fail closed; stays `PENDING_VERIFICATION` |
| **Parent Link** | `PENDING_VERIFICATION` | `REJECTED` | YES | `ADMINISTRATOR` only | Reason + evidence summary recorded | Redeemed invite **stays terminal `REDEEMED`** (non-replayable); enrollment unchanged | (1) `Decision`; (2) `Status Change`; (3) `Notification` | Email / optional WA | Fail closed; stays `PENDING_VERIFICATION` |
| **Parent Link** | `ACTIVE` | `SUSPENDED` | YES | `ADMINISTRATOR` only | Credible documented risk (`C-01`) | Access blocked; enrollment & academic history unchanged | (1) `Decision`; (2) `Status Change`; (3) `Notification` | **Immediate (default).** Delay is **not** automatic; requires documented permissible reason (child safety, account security, or investigation integrity) recorded in audit trail. Review: **≤ 24h**, then **every 24h**, **special eval at 72h** (no absolute max while credible risk persists). Dashboard/in-app reminders only; **no scheduler**. | *Authz failure:* denied; `stays ACTIVE`. *Transaction/state-write failure:* mutation does not commit; `stays ACTIVE` (safe retry). *Audit-write failure:* fail closed, no un-audited mutation; `stays ACTIVE`. *Temporary access restriction during active safeguarding risk if persistence fails:* **UNRESOLVED technical/governance question** (see §7 #8; no new rule invented). |
| **Parent Link** | `SUSPENDED` | `ACTIVE` | YES | `ADMINISTRATOR` only | Review complete (`OP-03`); safeguarding check | Restores access; prior suspension history kept | (1) `Decision`; (2) `Status Change`; (3) `Notification` | After decision | Fail closed; stays `SUSPENDED` |
| **Parent Link** | `ACTIVE` | `REVOKED` | YES | `ADMINISTRATOR` only | Verified grounds + clarification (or logged exception) | Access ended; enrollment & history unchanged | (1) `Decision`; (2) `Status Change`; (3) `Notification` | **After final decision** (or logged delay) | Fail closed; stays `ACTIVE` |
| **Parent Link** | `SUSPENDED` | `REVOKED` | YES | `ADMINISTRATOR` only | Verified grounds + clarification (or logged exception) | Access ended; enrollment & history unchanged | (1) `Decision`; (2) `Status Change`; (3) `Notification` | **After final decision** | Fail closed; stays `SUSPENDED` |
| **Parent Link** | `REVOKED` | `ACTIVE` | YES | `ADMINISTRATOR` only | Reinstatement review (`OP-03`); safeguarding respected | Restores access; prior revocation history **preserved** | (1) `Decision`; (2) `Status Change`; (3) `Notification` | After decision | Fail closed; stays `REVOKED` |
| **Parent Link** | Any | `ESCALATED_REVIEW` | **NO** | None | Prohibited DB status | Rejected (`400`/`422`) | — | None | No state change |
| **Parent Link** | `ACTIVE` | `REVOKED` (self) | **NO** | `PARENT` denied | No self-service revocation | Rejected (`403`) | — | None | No state change |
| **Invitation** | *(none)* | `PENDING` | YES | `ADMINISTRATOR` only | Unique `(institution, child, intendedAccount)` | Hashed code stored; plaintext shown once | (1) `Invitation` | Email / optional WA | Fail closed on duplicate (`409`) |
| **Invitation** | `PENDING` | `REDEEMED` | YES | Intended verified `PARENT` | ≤ 7 calendar days; exact verified account/email match | Creates `PENDING_VERIFICATION` link (single-use) | (1) `Identity Verification`; (2) `Invitation`; (3) `Status Change` | Pending screen | Hard reject mismatch; no replay |
| **Invitation** | `PENDING` | `EXPIRED` | YES | System (at operation) | > 7 calendar days (no scheduler) | Terminal; no `ACTIVE` link auto-revoked | (1) `Invitation` | None | Reject redeem (`EXPIRED`) |
| **Invitation** | `PENDING` | `REVOKED` | YES | `ADMINISTRATOR` only | Admin revoke or `B-01` email change | Terminal; `ACTIVE` links unaffected (`B-01`) | (1) `Invitation` | Optional | Fail closed on audit fail |
| **Invitation** | `REDEEMED`/`EXPIRED`/`REVOKED` | `PENDING` | **NO** | None | Terminal states — cannot reopen | Rejected (`409`) | — | None | Issue new unique invite |

**Cross-cutting transition guards:**
- **Invalid transitions & terminal states:** Rejected (`409`) with zero side effects.
- **Duplicate / replayed requests:** Safe idempotent handling — no duplicate link, duplicate invite, or corrupted state.
- **Concurrent operations:** Must prevent duplicate `PENDING` invites for `(institution, child, intendedAccount)` and double redemption *(exact DB primitive pending technical validation)*.
- **Audit-write failure:** Mandatory fail-closed invariant — no un-audited state mutation commits.

---

## 3. Complete Requirement-to-Test Traceability Matrix (27 / 27 Normative Requirements; 31 Unique Tests)

> **HTTP Status-Code Disclaimer (`XC-04` — ref `IAAC-001 v0.2-DRAFT (Rev 5)` §8.2):** Any HTTP status codes shown below (`401`, `403`, `404`, `409`, `423`, `503`) are **illustrative implementation recommendations only**, pending runtime validation. Normative security outcomes are: unauthorized requests denied, zero unauthorized data returned, non-disclosure of cross-tenant record existence, no bypass via alternate paths, and fail-closed on errors. **Zero tests have been executed or passed.**

| Contract | Req ID | Test ID | Positive Scenario | Positive Expected Result | Negative / Abuse Scenario | Negative Expected Result | Evidence for PASS / FAIL | Execution Status |
|---|---|---|---|---|---|---|---|---|
| `IAAC-001` | `IAAC-R01` | `TC-I-01` | Two distinct Firebase `uid`s authenticate and read their own links | Each `uid` receives strictly its own links | Attempt lookup or silent merge using matching/similar email across distinct `uid`s | Lookup/merge denied; zero cross-`uid` data exposed | Unit + API test log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R02` | `TC-I-02` | Valid Google Sign-In token with `emailVerified=true` calls redeem/portal | Accepted at L1 Authentication Identity | Google token with `emailVerified=false` or invalid/expired token | Denied *(illustrative `403`/`401`)*; zero access | API test log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R03` | `TC-I-03` | Parent A (`ACTIVE` on C1 in Inst A) calls published C1 through L1–L4 | Succeeds; only published C1 data returned | Cross-tenant Inst B, non-`ACTIVE` link, or unassigned C2 request | Denied at L2/L3/L4; zero bytes leaked | Layer-by-layer API trace | `NOT EXECUTED` *(`sessions_valid_after` sub-check: `BLOCKED — GOVERNANCE DEPENDENCY` / `G0-01B.3`)* |
| `IAAC-001` | `IAAC-R04` | `TC-I-04` | Parent A calls C1 using server-resolved `(institutionId, uid, studentId)` | Succeeds with exact server-bound scope | Submit tampered `studentId=C2`, `institutionId=B`, or `role=ADMINISTRATOR` | Server ignores/rejects overrides; zero C2/Inst B data | API negative test log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R05` | `TC-I-05A` | Controlled fixture: `Account: ACTIVE → SUSPENDED`, then `SUSPENDED → ACTIVE` (Link1 `ACTIVE`, Link2 `SUSPENDED`) | Suspend blocks all access while preserving Link1 `ACTIVE`; restore restores account access without altering Link1 | Check whether Link2 (`SUSPENDED`) auto-restores upon account recovery | Link2 **stays `SUSPENDED`**; zero auto-restore | State snapshot + API denial log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R05` | `TC-I-05B` | *Blocked pending `O-13` (authorized actor for Account suspend/restore undefined)* | N/A — cannot assert permitted production actor until `O-13` is resolved | Attempt invoking Account suspend/restore with any unapproved actor | Rejected; zero unsupported actor authority granted | Governance record + future API test | `BLOCKED — GOVERNANCE DEPENDENCY` *(`BLOCKED — PENDING O-13`)* |
| `IAAC-001` | `IAAC-R06` | `TC-I-06` | Parent A (`ACTIVE` on C1) reads published C1 report | Published C1 resource returned | Request draft, internal evidence, Admin note, IDN, C2, grading, or self-revoke | All denied; zero non-published/other-child/admin data returned | API + UI spec log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R07` | `TC-I-07` | *Prohibitive control:* `SUPER_ADMIN` accesses permitted platform-metadata view only | Platform metadata accessible with zero student/academic fields | `SUPER_ADMIN` attempts direct read, search, export, maintenance, backup, or indirect count of student/link data | All denied; zero bytes, counts, or existence oracles returned | API + audit log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R08` | `TC-I-08` | `ADMINISTRATOR` validates/approves/suspends/revokes Parent Link | Succeeds as sole authority with audit events | `GURU` or `KEPALA_SEKOLAH` attempts approve/co-approve/suspend/revoke | Denied *(illustrative `403`)*; state unchanged | API + state log | `NOT EXECUTED` |
| `IAAC-001` | `IAAC-R09` | `TC-I-09` | Healthy authz store evaluates authorized Parent A request | Succeeds normally | Simulated authz-store outage during protected request | Fails closed *(illustrative `503`)*; zero fallback allow or data leak | Fault-injection log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R01` | `TC-V-01` | `ADMINISTRATOR` records answers to all 4 independent verification questions and approves | Link transitions `PENDING_VERIFICATION → ACTIVE` | `ADMINISTRATOR` attempts approve with 1+ verification question missing | Approval blocked; link remains `PENDING_VERIFICATION` | Workflow + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R02` | `TC-V-02` | `ADMINISTRATOR` creates first `PENDING` invite for `(InstA, C1, intendedParent1)` | Exactly 1 `PENDING` invite created | Two concurrent create calls (or duplicate sequential call) for same tuple | Duplicate rejected *(illustrative `409`)*; only 1 `PENDING` exists | Concurrency test log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R03` | `TC-V-03` | Intended verified Parent redeems valid `PENDING` invite within 7 calendar days; DB stores hash | Invite → `REDEEMED`; link → `PENDING_VERIFICATION`; hash only at rest | Redeem expired (>7d), replay `REDEEMED`, redeem `REVOKED`, or search DB/audit for plaintext code | All rejected; zero plaintext code found in DB or audit logs | DB + API + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R04` | `TC-V-04` | Redeeming account/email exactly matches intended binding (`p1@x`) | Redemption accepted (`PENDING → REDEEMED`) | Mismatched verified account/email (`p2@x`) attempts redemption | Hard reject *(illustrative `403`)*; no bypass; invite stays `PENDING` | API + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R05` | `TC-V-05` | `ADMINISTRATOR` reviews enrollment record + contextual KK/verbal summary manually | Decision recorded with verbal summary tagged non-written; zero auto-score fields | Attempt to trigger automatic evidence scoring or auto-approve solely on KK upload | Blocked; no score computed; KK does not auto-prove legal guardianship | UI/API + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R06` | `TC-V-06` | Invitation delivered via WhatsApp + Parent completes independent verified auth | Delivery succeeds; independent verification proceeds normally | Parent presents WhatsApp message alone without verified auth/account match | Zero access; WA does not establish identity or authority | Workflow + API log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R07` | `TC-V-07` | Verified email change (`B-01`) with `PENDING` invite and `ACTIVE` link | Old `PENDING` invite `REVOKED`; new invite issued; `uid` preserved | Check whether existing `ACTIVE` link is dropped or auto-revoked | Existing `ACTIVE` link **remains `ACTIVE`** | State + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R08` | `TC-V-08` | `B-02` dispute flagged, reviewed, and resolved to `ACTIVE` or `REJECTED` via approved audit categories | Disputed link stays `PENDING_VERIFICATION` during review, then resolves validly; undisputed `ACTIVE` kept | Attempt to activate link while dispute guard is active, or write `ESCALATED_REVIEW` | Blocked; zero Parent Portal access; zero new DB status created | State + audit log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R09` | `TC-V-09` | `ADMINISTRATOR` reinstates `REVOKED` link after review with no safeguarding risk | Link → `ACTIVE`; new audit event emitted; prior revocation history preserved | Adult agreement requests reinstatement while active child-safeguarding risk persists | Reinstatement rejected; link stays `REVOKED`; safeguarding prioritized | Audit + state log | `NOT EXECUTED` |
| `VBAC-001` | `VBAC-R03`/`R04` | `TC-V-10` | Invite redeemed → `PENDING_VERIFICATION`; `ADMINISTRATOR` rejects link; new invite issued separately | Link → `REJECTED`; original invite stays `REDEEMED`; fresh invite works separately | Parent attempts to replay original redeemed invitation code after link rejection | Replay rejected; invite remains terminal `REDEEMED` | State + audit log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R01` | `TC-L-01` | Persistence writes valid Account, Link, and Invitation enum values | Valid transitions succeed | Attempt to write invalid status `ESCALATED_REVIEW` or unknown enum value | Rejected *(illustrative `400`/`422`)*; no write occurs | Validation test log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R02` | `TC-L-02` | Student enrolled; `ACTIVE` link suspended/revoked; `PENDING` invite expires | Link/invite transitions succeed independently | Check student enrollment, learning group, academic history, and other `ACTIVE` links | All remain completely unchanged; zero cascade mutation | State snapshot | `NOT EXECUTED` |
| `LAC-001` | `LAC-R03` | `TC-L-03` | `ADMINISTRATOR` suspends `ACTIVE` link with credible documented risk (`C-01`) | Link → `SUSPENDED`; enrollment preserved | Attempt to suspend `ACTIVE` link based **only** on an anonymous report | Insufficient grounds for suspension; anonymous report may trigger investigation only | Decision + audit log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R04` | `TC-L-04` | Valid revocation (verified grounds + clarification or logged exception) followed by valid reinstatement | Link → `REVOKED` then `ACTIVE`; revocation history intact; new audit event emitted | Attempt revocation without verified grounds or without clarification/logged exception | Revocation rejected; link state unchanged | Audit trail | `NOT EXECUTED` |
| `LAC-001` | `LAC-R05` | `TC-L-05` | Immediate suspension notification sent; OR permissible delay logged w/ reason, **Administrator completes documented case reviews** (≤ 24h, every 24h, special eval at 72h), and dashboard/in-app reminder is displayed | Notification/delay audit & review-completion records emitted; reminder shown as aid only; **zero scheduler job** | Attempt to delay notification **without** documented permissible reason, treat an **in-app reminder alone as a completed review**, or register a background scheduler | Delay rejected; **reminder ≠ completed review** (review remains overdue until Administrator records it); zero scheduler/cron jobs created | UI + audit log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R06` | `TC-L-06` | Multi-event approval emits distinct events each carrying 1 of 7 approved categories + shared `correlation_id` | All emitted events pass single-category check and link via `correlation_id` | Attempt to emit multi-category event or unapproved 8th category | Rejected by validation | Schema/unit log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R07` | `TC-L-07` | Authorized correction appends a new audit event referencing prior `event_id` | Correction event appended; original event preserved unmodified | Attempt to overwrite/delete audit event, or log plaintext invite code/sensitive email | Overwrite/delete denied; plaintext PII/codes rejected from logs | Audit + negative log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R08` | `TC-L-08` | `ADMINISTRATOR` reads/downloads/exports sensitive evidence | `Evidence` audit event emitted with `outcome=SUCCESS` and all 9 required fields (no content) | Unauthorized actor (`GURU`) attempts to read/download/export sensitive evidence | Access denied AND `Evidence` audit event emitted with `outcome=DENIED` and all 9 fields | Audit log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R09` | `TC-L-09` | After `max(T_end, T_close) + 5y` with **no** active legal hold, secure deletion runs | Records securely deleted; deletion audit metadata recorded | Attempt deletion **before** `max(T_end, T_close) + 5y` OR while legal hold is active | Deletion blocked *(illustrative `409`)*; records preserved intact | Unit/integration log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R09` | `TC-L-10` | Normal state mutation with healthy audit sink | State mutation commits together with linked audit event(s) | Simulated audit-sink failure during Link approve/suspend/revoke | Operation fails closed; zero un-audited state mutation commits | Fault-injection log | `NOT EXECUTED` |
| `LAC-001` | `LAC-R09` | `TC-L-11` | Single valid state-transition request executes | State transitions once; expected single-category events emitted | Replay identical transition request twice (duplicate/concurrent) | Safe no-op / rejected *(illustrative `409`)*; no duplicate link or state corruption | Integration log | `NOT EXECUTED` |

---

## 4. Coverage Statistics

| Metric | Count | Method |
|---|---:|---|
| Total normative requirements | **27** | `IAAC-R01`–`R09` (9) + `VBAC-R01`–`R09` (9) + `LAC-R01`–`R09` (9) |
| Requirements with complete pos. + neg. **design** scenarios | **26** | `IAAC-R01`–`R04`, `R06`–`R09` (8); `VBAC-R01`–`R09` (9); `LAC-R01`–`R09` (9) — *excl. `IAAC-R05` actor-authz portion blocked pending `O-13`* |
| Requirements with partial **design** coverage | **1** | **`IAAC-R05`**: state invariant (`TC-I-05A`) complete (`NOT EXECUTED`), actor authorization (`TC-I-05B`) **`BLOCKED — PENDING O-13`** |
| Requirements without **design** coverage | **0** | Non-overlapping |
| Unique test IDs | **31** | `TC-I-01`–`04`, `TC-I-05A`, `TC-I-05B`, `TC-I-06`–`09` (10) + `TC-V-01`–`10` (10) + `TC-L-01`–`11` (11) |
| Execution status breakdown | **30 `NOT EXECUTED` / 1 `BLOCKED — GOVERNANCE DEPENDENCY`** | `TC-I-05B` blocked pending `O-13`; `TC-I-03` sub-check `sessions_valid_after` blocked pending `G0-01B.3` |
| Duplicate / invalid test IDs | **0** | Checked programmatically |
| **Complete design coverage %** | **96.3% (`26 / 27`)** | *100.0% mapped (`27/27`), 96.3% complete (`26/27`), 3.7% partial (`1/27` — `IAAC-R05` pending `O-13`); **runtime execution: `0 / 31 = 0.0%`*** |

---

## 5. Stage 2C.2 → Stage 2C.3 Correction Log

| Defect ID | Correction Applied | Exact Location |
|---|---|---|
| `DEF-I01` | Removed `iat >= sessions_valid_after` from hard normative requirements; moved to `G0-01B.3` dependency | `IAAC-001` §5 (`IAAC-R03`), §12 |
| `DEF-I02` | Aligned 4 authorization layer names exactly: *Authentication Identity, Institutional Authorization, External Relationship Identity, Resource Authorization* | `IAAC-001` §4, §5 (`IAAC-R03`) |
| `DEF-I03` | Added dedicated tests `TC-I-01`–`09` covering every `IAAC-R01`–`R09` | Pack §3 |
| `DEF-V01` | Added dedicated tests `TC-V-01`–`09` incl. 4 questions, concurrency, KK, no scoring, WA, reinstatement | Pack §3 |
| `DEF-V02` | Documented non-replayable `REDEEMED` invite after Link `REJECTED` + test `TC-V-10` | `VBAC-001` §6; Pack §2, §3 |
| `DEF-L01` | Removed `SUPER_ADMIN` Account suspension/restoration authority; marked **`UNRESOLVED (O-13)`** | `IAAC-001` §7; `LAC-001` §5, §7; Pack §2 |
| `DEF-L02` | Enforced exactly 1 audit category per event + shared `correlation_id` across all matrix rows | `LAC-001` §5 (`LAC-R06`); Pack §2 |
| `DEF-L03` | Defined 9 minimum sensitive evidence access fields + `SUCCESS` and `DENIED` logging | `LAC-001` §5 (`LAC-R08`); Pack §3 (`TC-L-08`) |
| `DEF-L04` | Added dedicated tests `TC-L-01`–`11` incl. `R02`, `R05`, `R07`, audit-write failure, replay, secure deletion | Pack §3 |

---

## 6. Unresolved Owner Decisions (Kept Open)

- **`G0-01B.1`** — `KEPALA_SEKOLAH` role boundary vs. delegated `ADMINISTRATOR` permission.
- **`G0-01B.2`** — School Access Key adoption vs. deferral.
- **`G0-01B.3`** — `sessions_valid_after` app-level revocation verification.
- **`O-10`** — UU PDP legal retention, legal hold, and secure deletion validation.
- **`O-13`** — Platform control plane, provisioning, tenant isolation, and Account suspension/restoration authority.
- **`U25-004`** — IDN / safeguarding permissions & workflow.
- **`U25-006`** — Report publication & Principal review authority.

*(The seven audit categories are already approved and are NOT reopened.)*

## 7. Technical Assumptions Requiring Future Validation

1. Exact hash algorithm & stretching parameters for invitation codes (`VBAC-R03`).
2. Exact DB index / atomic concurrency primitive for `(institutionId, studentId, intendedParentAccount)` uniqueness (`VBAC-R02`).
3. Exact timezone / day-boundary convention for 7-calendar-day expiry (`VBAC-R03`).
4. Exact atomic infrastructure mechanism ensuring fail-closed audit writes (`LAC-R09`).
5. Exact idempotency/replay storage pattern (`LAC-R09`).
6. Exact secure deletion mechanism across backups and exports (`LAC-R09`, `O-10`).
7. Exact `sessions_valid_after` propagation & enforcement latency (`G0-01B.3` / `P0-REV-01B`).
8. **Unresolved question (`ACTIVE → SUSPENDED` persistence failure):** Whether a temporary out-of-band access restriction should be applied during active credible safeguarding risk when suspension state/audit persistence fails, without mutating `PARENT_LINK_STATUS` (no new business rule invented here).

## 8. Read-Only Verification Statement

Zero tracked repository files outside `docs/governance/owner-review/` were modified during integration. Original Stage 2C.3 / 2C.3.3 review drafts originated in a non-repository artifact directory before PR #1 integration.

`STAGE 2C.3.3 CORRECTION OUTPUT — PENDING INDEPENDENT REVIEW`
