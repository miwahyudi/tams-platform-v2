# Antigravity Execution Guide — TAMS v2.5

Status: Initial execution instruction. Antigravity is an engineering executor, not the authority to approve governance changes.

## 1. Mandatory reading
Read in this order:
1. /AGENTS.md
2. /README.md
3. /docs/governance/V2.4_BASELINE_REGISTER.md
4. /docs/governance/TAMS_DECISION_LOG_v2.5.md
5. /docs/architecture/TAMS_MASTER_ARCHITECTURE_v2.5.md
6. /docs/roadmap/TAMS_ROADMAP_DEPENDENCY_MAP_v2.5.md
7. /docs/engineering/REPOSITORY_BOOTSTRAP_SPEC.md

## 2. Current repository state
This repository currently contains governance and planning documents only. It is not an application implementation. Do not assume folders/packages in the target architecture already exist.

## 3. First assignment — audit only
Do not write application code in the first task.

Inspect the legacy repository identified by the project owner and produce:
- repository inventory and current branch/commit;
- framework/runtime/dependency inventory;
- module and domain inventory;
- persistence and API inventory;
- authentication, authorization, and instance-scope findings;
- tests, CI, deployment, backup/restore findings;
- localStorage/mock/in-memory usage;
- security risks and unauthenticated endpoints;
- migration classification for each significant component: KEEP, REFACTOR, REPLACE, DROP;
- evidence references (file paths and line numbers where possible).

Do not infer that a feature is production-ready from its UI or prototype.

## 4. Second assignment — Phase 0 and O-13 evidence plan
After the audit, prepare a test plan and decision package for:
- token verification, expiry, revocation, and account recovery;
- server-only Firestore access and browser deny rules;
- instance activation, membership, and School Access Key lifecycle;
- SUPER_ADMIN separation from academic records;
- per-instance database/API isolation;
- capacity and quota enforcement;
- Drive drive.file consent, ownership, refresh, quota, recovery, and export;
- malformed XLSX handling;
- backup/restore and disaster recovery;
- deployment tier limits, costs, and 50-concurrent-user load target.

Separate observed facts, test results, assumptions, and unresolved decisions.

## 5. Work authorization gates
Do not begin Phase 1 implementation until:
- Phase 0 has a dated PASS report for required platform/security capabilities;
- O-13 has an explicitly approved architecture and testable isolation model;
- identity, membership, RBAC, and record-scope contracts are approved;
- no unresolved decision is being silently guessed by implementation.

If a provider-tier limitation prevents a required security control, report the blocker and propose alternatives with cost/impact. Do not weaken security to preserve a zero-cost target.

## 6. Output format for each task
Provide:
1. Summary and status.
2. Evidence inspected.
3. Findings separated into VERIFIED, NOT VERIFIED, ASSUMPTION, and UNRESOLVED.
4. Risks ranked by severity.
5. Proposed next actions.
6. Files changed (must be none for the first audit task).
7. Tests run and exact results.

## 7. Data and privacy
Use synthetic data only. Never copy real student/guardian information into this repository, test fixtures, logs, screenshots, or prompts. SUPER_ADMIN must never receive access to student academic/developmental records.

## 8. Suggested first prompt
"Read AGENTS.md and all mandatory governance/architecture documents. Perform the first-assignment legacy repository audit described in docs/engineering/ANTIGRAVITY_EXECUTION_GUIDE.md. Audit only: do not edit code, do not create implementation scaffolding, and do not change any governance decision. Report findings with repository paths and evidence, classify migration candidates KEEP/REFACTOR/REPLACE/DROP, and identify Phase 0/O-13 blockers."
