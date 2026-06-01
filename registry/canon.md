# Canon

Validated repository-level reference records.

Canon requires stronger evidence than Register or Freeze. Items should only be promoted to Canon after audit, counterexample testing, and clear boundary confirmation.

## Canon Scope Requirement

Every Canon record must explicitly state its Canon Scope.

Allowed scope values:

```text
Repository
System
Subsystem
Local
Claim
```

Definitions:

- `Repository` — accepted by whole repository governance and listed in this Canon registry.
- `System` — accepted within one major system, such as VCA, VPB, or PGS, but not automatically repository-wide.
- `Subsystem` — accepted within a sub-branch, module, theory family, or local architecture.
- `Local` — local working canon for a limited research branch or project context.
- `Claim` — a file claims canon status but has not yet passed repository canon reconciliation.

If Canon Scope is missing, the item must be treated as:

```text
Unreconciled Canon Claim
```

Repository-level Canon must appear in this file or a future canonical `01_Registry/Canon/` location after migration.

Related audits:

- `audits/CANON-AUDIT-001-repository-canon-status-reconciliation.md`
- `audits/CANON-AUDIT-002-graphic-native-canon-scope-audit.md`

## Entry Format

```md
## CAN-YYYYMMDD-XXX｜Title

- Status: Canon
- Canon Scope: Repository / System / Subsystem / Local / Claim
- Date:
- Related System:
- Canon Definition:
- Validation Basis:
- Boundary:
- Known Limitations:
- Governance Rule:
- Source Audit:
```

## Entries

_No repository-level canon entries added during repository initialization._
