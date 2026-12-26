# `VBAC-001` — Verification & Evidence Contract

## 1. Document Metadata & Draft Status

| Field | Value |
|---|---|
| **Contract ID** | `VBAC-001` |
| **Version** | `0.2-DRAFT (Rev 3)` *(aligned with §13 Change History; document revision ID only)* |
| **Document Status** | `DRAFT SPECIFICATION — CORRECTED, PENDING OWNER REVIEW` |
| **Repository Reference** | `miwahyudi/tams-platform-v2` (`main` @ `c19351500aecfd7bcfa88c562b36689b478abe32`) |
| **Repository Location** | `docs/governance/owner-review/VBAC-001_v0.2-DRAFT.md` *(original pre-integration source: non-repository Stage 2C review artifact directory)* |
| **Runtime Status** | `NOT IMPLEMENTED / NOT VERIFIED` |
| **Last Updated** | 2026-12-26 |

> **Governance Notice:** Draft technical specification (Stage 2C.3.3 correction output) prepared for independent review and Project Owner review. Not an Owner-approved contract; does not authorize Phase 0B, Phase 1, coding, schema changes, deployments, or real student data use.

## 2. Purpose & Scope

Defines the four independent verification questions, institution-scoped invitation uniqueness and lifecycle rules, contextual evidence evaluation, email change behavior (`B-01`), conflicting guardian claims (`B-02`), WhatsApp limitations (`OP-01`), and reinstatement verification requirements (`OP-03`).

## 3. Authority References

`TAMS-GOV-U25-003 v1.1` (Controlled Reconstruction — Owner-approved decisions `OP-01`, `OP-02`, `OP-03`, `B-01`, `B-02`); `D-25` (Google Sign-In); companion drafts `IAAC-001 v0.2-DRAFT (Rev 4)`, `LAC-001 v0.2-DRAFT`.

## 4. Definitions & Terminology

- **Firebase `uid` (Primary Account Identity):** Immutable authentication identifier representing a user account. **Never** interchangeable with email.
- **Verified Email (Account Attribute):** Verifiable email attribute (`emailVerified = true`) attached to an account. Used for exact invitation-matching checks and subject to `B-01` on verified email change; **never** substitutes for Firebase `uid`.
- **Intended Parent Account (`intendedParentAccount`):** Conceptual target identity binding recorded on an invitation against which redemption is matched (ensuring the redeeming verified account and email match the intended recipient). Not interchangeable with Firebase `uid` or raw email alone.
- **Invitation Uniqueness Tuple:** Conceptual rule **`(institutionId, studentId, intendedParentAccount)`** ensuring at most one active `PENDING` invitation per institution, child, and intended Parent account. *(Exact database schema/index implementation remains a technical validation dependency — NOT prescribed here.)*
- **Contextual Evidence:** Documents (e.g., KK), school confirmations, or summarized verbal statements assessed by the `ADMINISTRATOR` without automated scoring.

## 5. Normative Requirements

- **`VBAC-R01` (Four Independent Verification Questions — `MUST`):** Before activating any Parent Link (`PENDING_VERIFICATION` → `ACTIVE`), the `ADMINISTRATOR` **MUST** independently verify and record answers to:
  1. **Account Identity:** Is the redeeming Firebase `uid` authenticated with a verified email matching the intended account?
  2. **Child Identity:** Does the link reference the correct enrolled `studentId` within this institution?
  3. **Relationship Validity:** Do enrollment records and contextual supporting evidence establish the Parent/Guardian–Child relationship?
  4. **Authorization and Safeguarding:** Are there any conflicting guardian claims (`B-02`), legal restrictions, or credible child-safety concerns?
- **`VBAC-R02` (Institution-Scoped Invitation Uniqueness — `MUST`):** At most one active `PENDING` invitation **MUST** exist for the tuple **`(institutionId, studentId, intendedParentAccount)`**, including under concurrent creation attempts. *(Exact database index / concurrency mechanism is a technical decision requiring validation — NOT prescribed here.)*
- **`VBAC-R03` (Invitation Lifecycle & Security — `MUST`):** Every invitation **MUST** be unique, **single-use** (`PENDING` → `REDEEMED`), **revocable** (`PENDING` → `REVOKED`), valid for **seven (7) calendar days**, and stored **hashed at rest** (no plaintext code in persistence or audit logs). Expiry **MUST** be evaluated at relevant operations (no scheduler authorized per `OP-04`/`F-02`). *(Exact hash algorithm and timezone/boundary convention are technical decisions requiring validation — NOT prescribed here.)*
- **`VBAC-R04` (Exact Intended-Account Matching — `MUST` / `MUST NOT`):** Invitation redemption **MUST** require exact matching against the intended verified account/email (where verified email is an account attribute and Firebase `uid` remains primary identity). Any account/email mismatch **MUST** be hard-rejected **without bypass**.
- **`VBAC-R05` (Primary Source & Contextual Evidence Evaluation — `MUST` / `MUST NOT`):** School enrollment records **MUST** be the primary verification source. Supporting evidence **MUST** be evaluated contextually and based on risk (`OP-02`). **KK MUST NOT automatically prove legal guardian authority.** **Verbal evidence MUST** be accurately summarized and **MUST NOT** be represented as signed written evidence. **Automatic evidence scoring or weighted grading MUST NOT be performed.**
- **`VBAC-R06` (WhatsApp Limitation — `MUST` / `MUST NOT`):** Per `OP-01`, WhatsApp **MAY** serve as an optional alternative or supplementary communication/delivery channel. Independent identity verification **MUST** remain mandatory. WhatsApp **MUST NOT** establish identity, legal relationship, or guardian authority.
- **`VBAC-R07` (Email Change Behavior `B-01` — `MUST` / `MUST NOT`):** On verified email change, the old `PENDING` invitation **MUST** be revoked and a new invitation issued to the new verified email. Firebase `uid` **MUST** remain primary identity. Existing `ACTIVE` Parent Links **MUST NOT** be automatically revoked.
- **`VBAC-R08` (Conflicting Guardian Claims `B-02` — `MUST` / `MUST NOT`):** When guardian claims conflict, the disputed link **MUST** remain in **`PENDING_VERIFICATION`**. Activation **MUST** be blocked by an **operational guard** while the dispute is unresolved, granting **zero Parent Portal access**. The `ADMINISTRATOR` examines the claims and records the assessment and subsequent decision using the **approved audit categories** (`Assessment`, `Decision`, `Status Change` as applicable, linked via `correlation_id`). After review, the `ADMINISTRATOR` **MAY** proceed to `ACTIVE` or `REJECTED`, subject to approved policy. Undisputed `ACTIVE` links **MUST** remain active unless separate account-level risk justifies broader suspension. **No `ESCALATED_REVIEW` or any new Parent Link database status MUST be created.**
- **`VBAC-R09` (Reinstatement Verification & Safeguarding — `MUST` / `MUST NOT`):** Per `OP-03`, reinstatement after suspension or revocation **MUST** require `ADMINISTRATOR` review of grounds and identity/relationship validity. A new invitation is not mandatory if identity and verification remain valid (`MAY` omit). Formal written documents are not mandatory in every case (`MAY` omit). **Adult agreement MUST NOT override child safeguarding concerns.**

### Technical Recommendations (`SHOULD`)

- **`VBAC-REC-01` (`SHOULD`):** Display generated invitation code plaintext **once** at issuance; rate-limit redemption attempts per account and IP.
- **`VBAC-REC-02` (`SHOULD`):** Perform constant-time hash comparison during redemption.

## 6. State & Transition Reference

Drives `INVITATION_STATUS` (`PENDING`, `REDEEMED`, `EXPIRED`, `REVOKED`) and `PARENT_LINK_STATUS` entry/verification (`PENDING_VERIFICATION` → `ACTIVE` / `REJECTED`). **Important edge case (`DEF-V02`):** If an invitation is validly redeemed (`PENDING` → `REDEEMED`) creating `PENDING_VERIFICATION`, and the `ADMINISTRATOR` later rejects the link (`PENDING_VERIFICATION` → `REJECTED`), the invitation **remains terminal `REDEEMED`** and **cannot be replayed** — a new unique invitation must be issued for any future attempt.

## 7. Authorization & Responsibility Matrix

| Verification Action | `ADMINISTRATOR` | `TEACHER` | `KEPALA_SEKOLAH` | `SUPER_ADMIN` | `PARENT` |
|---|---|---|---|---|---|
| Issue / Revoke Invitation | **ALLOW** | DENY | DENY | DENY | DENY |
| Redeem Invitation | N/A | DENY | DENY | DENY | **ALLOW** (intended verified account only) |
| Evaluate Evidence / 4 Questions | **ALLOW** | DENY | DENY | DENY | DENY |
| Resolve `B-02` Conflict / Approve / Reject | **ALLOW** | DENY | DENY | DENY | DENY |
| Review & Decide Reinstatement (`OP-03`) | **ALLOW** | DENY | DENY | DENY | DENY |

## 8. Error & Failure Conditions

Duplicate `PENDING` invite for `(institutionId, studentId, intendedParentAccount)` (`409`); expired invitation > 7 calendar days (`EXPIRED`); already redeemed (`REDEEMED` — non-replayable); revoked (`REVOKED`); unverified email (`403`); account/email mismatch (hard reject `403`, no bypass); rate-limit exceeded (`429`); `B-02` disputed pending link (activation paused, zero access).

## 9. Security & Privacy Constraints

No plaintext invitation codes stored or logged; no sensitive email addresses in audit logs; minimal evidence retention; verbal evidence clearly tagged distinct from signed documents; no automatic evidence scoring; non-oracle error messages.

## 10. Testable Invariants

- `INV-VBAC-01`: At most one `PENDING` invitation exists per `(institutionId, studentId, intendedParentAccount)` even under concurrency.
- `INV-VBAC-02`: Zero `PENDING_VERIFICATION` links become `ACTIVE` without documented evaluation of all four verification questions.
- `INV-VBAC-03`: Zero `REDEEMED`, `EXPIRED`, or `REVOKED` invitations can be redeemed again (even if the resulting link was `REJECTED`).
- `INV-VBAC-04`: Zero `ESCALATED_REVIEW` database records exist.

## 11. Acceptance Criteria

All normative requirements `VBAC-R01`–`VBAC-R09` map to dedicated positive and negative tests in `STAGE_2C_3_TRACEABILITY_AND_VALIDATION_PACK.md` §3 (`NOT EXECUTED`).

## 12. Dependencies & Unresolved Items

- **`O-10`:** Legal sufficiency of evidence/retention under UU PDP (`OPEN`).
- **`O-13`:** Control plane & tenant isolation topology (`OPEN`).
- **Technical decisions pending validation:** exact hash algorithm, exact database uniqueness index/concurrency primitive, exact timezone/day-boundary rule for 7-calendar-day expiry, and UI badge text for paused `B-02` pending link.

## 13. Change History

| Version | Date | Summary |
|---|---|---|
| `0.1-DRAFT` | 2026-12-26 | Stage 2C.2 initial draft. |
| `0.2-DRAFT` | 2026-12-26 | Stage 2C.3 controlled correction: resolved `DEF-V01` (added dedicated tests for `R01`, `R05`, `R06`, `R09`, concurrency, KK, no scoring, WhatsApp) and `DEF-V02` (redemption → link `REJECTED` non-replayability); clarified `uid` vs verified email, non-scheduler expiry evaluation, and non-prescribed hash/index/timezone. |
| `0.2-DRAFT (Rev 2)` | 2026-12-27 | Applied `XC-07`: clarified `B-02` activation pause semantics (disputed link stays `PENDING_VERIFICATION`, activation blocked by operational guard, zero Parent Portal access, assessment/decision recorded via approved audit categories, proceeds to `ACTIVE` or `REJECTED` after review; no `ESCALATED_REVIEW` or new DB status). |
| `0.2-DRAFT (Rev 3)` | 2026-12-27 | Applied `XC-14`: clarified conceptual separation among Firebase `uid` (primary identity), verified email (account attribute), `intendedParentAccount` (target binding), and `(institutionId, studentId, intendedParentAccount)` uniqueness tuple without prescribing DB schema or index implementation. |
