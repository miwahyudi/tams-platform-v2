# TAMS Stage 2C.4 — Owner Decision Register (Open Items Only)

**Task ID:** `TAMS-GOV-DOC-CONSOLIDATION-2C.4`  
**Status:** `OPEN ITEMS REGISTER — NO DECISIONS RESOLVED HERE`  
**Date:** 2026-12-27

> **Rule:** None of the eight items below are resolved, reinterpreted, or approved by Stage 2C.4. The **seven approved audit categories** are closed and intentionally excluded from this register.

| ID | Existing Reference | What Requires Owner Decision | Consequence of Leaving Unresolved | Current Status |
|---|---|---|---|---|
| **`G0-01B.1`** | `V2.4_BASELINE_REGISTER.md` #4 vs. v2.4 `D-40`/`D-44`/`D-47` (`DEC-O13-06`) | Reconcile whether `KEPALA_SEKOLAH` receives delegated `ADMINISTRATOR` functions or remains strictly separate under single-role model. | `KEPALA_SEKOLAH` permissions in `IAAC-001` §7 remain `UNRESOLVED`; blocks Phase 0B `G0-06` RBAC sign-off. | `OPEN — PENDING OWNER DECISION` |
| **`G0-01B.2`** | `V2.4_BASELINE_REGISTER.md` #5 vs. legacy v2.4 (`DEC-O13-07`) | Adopt or explicitly defer **School Access Key** (not present in legacy v2.4 @ `47f747b`). | Onboarding stays on direct invitation; conditional gate `G0-07` remains inactive. | `OPEN — PENDING OWNER DECISION` |
| **`G0-01B.3`** | `PHASE_0_EVIDENCE_TEST_PLAN.md`; `IAAC-001` §5 (`IAAC-R03`), §12 | Verify and approve app-level **`sessions_valid_after`** revocation requirement against authoritative v2.4 source. | `TC-I-03` `sessions_valid_after` sub-check remains `BLOCKED — GOVERNANCE DEPENDENCY`; blocks `G0-03` revocation gate. | `OPEN — TECHNICAL / GOVERNANCE DEPENDENCY` |
| **`O-10`** | `TAMS_DECISION_LOG_v2.4.md`; `IAAC-001` §12, `LAC-001` §12 | Validate UU PDP legal compliance for retention (`max(end, close) + 5 yrs`), export, backup/restore, legal hold, and secure deletion across backups/exports. | Export/backup permissions in `IAAC-001` §7 remain `UNRESOLVED`; no real student data onboarding permitted. | `OPEN — PENDING OWNER DECISION` |
| **`O-13`** | `O13_ARCHITECTURE_DECISION_PACKAGE.md`; `IAAC-001` §4, §7, §11; `PACK` §2 | Select platform control-plane & physical vs. logical tenant isolation topology, replace static `ADMIN_EMAILS`, and assign **`Account` suspension/restoration authority**. | `TC-I-05B` and both `Account` transitions stay `BLOCKED / CONDITIONAL — PENDING O-13`; blocks `G0-02B`, Phase 0B, and Phase 1. | `OPEN — PENDING OWNER DECISION` |
| **`U25-004`** | `TAMS_DECISION_LOG_v2.5.md`; `UX-OWN-003`; `IAAC-001` §7 | Define IDN / safeguarding permissions, creation, viewing, escalation, and break-glass audit workflow. | IDN remains **non-active** (zero screens, routes, tabs, menus, or teacher actions). | `OPEN — PENDING OWNER DECISION` |
| **`U25-006`** | `TAMS_DECISION_LOG_v2.5.md`; `UX-OWN-001`; `IAAC-001` §7 | Define final report publication authority, conditional Principal quality/completeness review, and parent visibility for superseded correction versions. | Publication/review UI state machine (`SCR-RPT-003`/`004`) remains blocked. | `OPEN — PENDING OWNER DECISION` |
| **`ACTIVE → SUSPENDED` Persistence Failure** | `STAGE_2C_3_TRACEABILITY_AND_VALIDATION_PACK.md` §2 & §7 #8 | Decide whether a temporary out-of-band access restriction should be applied during active credible safeguarding risk when suspension state/audit persistence fails, without mutating `PARENT_LINK_STATUS`. | Behavior during that exact rare failure remains undefined beyond fail-closed transaction rollback (`stays ACTIVE`). | `OPEN — UNRESOLVED TECHNICAL / GOVERNANCE QUESTION` |

*Optional Note:* Any future resolution must be recorded explicitly by the Project Owner with date, decision rationale, and affected contract/gate references.
