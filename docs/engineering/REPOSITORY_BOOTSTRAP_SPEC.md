# Repository Bootstrap Specification

Repository: miwahyudi/tams-platform-v2  
Status: Initial engineering proposal.

## 1. Repository strategy
This is the new v2.5 development line. The previous repository remains an archive and selective migration source. Do not copy the entire codebase. Keep this repository private.

## 2. Target structure

```text
.
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── governance/
│   ├── architecture/
│   ├── roadmap/
│   ├── engineering/
│   ├── specifications/
│   │   ├── shared-core/
│   │   ├── curriculum-intelligence/
│   │   ├── academic-reporting/
│   │   ├── sdp/
│   │   ├── dms/
│   │   └── academic-engines/
│   ├── audits/
│   └── migration/
├── apps/
│   ├── portal/
│   └── school/
├── packages/
│   ├── shared-core/
│   ├── academic-common/
│   ├── curriculum-core/
│   ├── reporting-core/
│   └── document-core/
├── engines/
│   ├── paud/
│   ├── sd/
│   ├── smp/
│   └── sma/
├── services/
│   ├── identity/
│   ├── instance-registry/
│   ├── audit/
│   ├── notification/
│   └── document-management/
├── infrastructure/
│   ├── firestore/
│   ├── cloud-run/
│   └── security/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    └── security/
```

Do not create every directory/package empty just to match the diagram. This is a target map, not a mandate for premature microservices.

## 3. Branching
Proposal: protect main as the releasable baseline. Use feat/<scope>-<name>, fix/<scope>-<name>, docs/<scope>-<name>, and security/<scope>-<name>. Changes to main should use Pull Requests with review, passing CI, and resolved conversations.

## 4. Versioning
Governance and software release versions are separate. v2.4 remains the historical baseline. v2.5 documents remain proposals until approved. Use SemVer once software releases exist. Record material architecture/access decisions in the Decision Log.

## 5. Engineering conventions
Initial proposal: TypeScript strict mode; canonical domain types; runtime validation at API boundaries; server-side authorization for role, instance, and record scope; asynchronous repositories for persistence/network access; no browser direct Firestore access; no secrets in source control; no AI runtime; unit, contract, integration, and negative security tests.

## 6. CI
Minimum pipeline: lockfile-based install, formatting/lint, typecheck, unit tests, contract/integration tests, dependency and secret scanning, build, and security checks on authorization/data-access changes. Build pass is not security acceptance. Cloud tests use isolated projects/emulators and synthetic data.

## 7. Data policy
Use synthetic fixtures. Separate development, staging, and production. Never commit service-account keys, OAuth refresh tokens, access tokens, student exports, or production logs containing personal data. Define classification, retention, deletion, backup, and restore before production onboarding.

## 8. Migration
Classify each legacy candidate as KEEP, REFACTOR, REPLACE, or DROP after behavior, dependency, license, and security review. Add tests and document contract/data migration. No blind copy.

## 9. Execution order
Verify repository/branch access; review docs; add complete approved Governance v2.4 source files; close Phase 0 and O-13; define contracts and threat model; implement the smallest secure platform foundation; then Shared Core and PAUD.

## 10. Definition of Done
Each PR states scope, rationale, test evidence, security impact, migration impact, and documentation updates. UI-only completion is not a production feature.
