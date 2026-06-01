# GOV-LIFE-001｜Repository Lifecycle Governance Consolidation

Status: Register
Date: 2026-06-01
Type: Governance Consolidation Record
Related Governance: GOV-FS-001, GOV-FS-003, GOV-TERM-002, GOV-REG-004
Related Audit: `audits/FS-AUDIT-002-governance-folder-consolidation-audit.md`

---

## Purpose

Consolidate the repository lifecycle semantics currently distributed across multiple governance files.

This record is a consolidation baseline. It does not delete or supersede legacy lifecycle files yet.

---

## Source Records

This consolidation draws from:

- `governance/status-definition.md`
- `governance/registry_lifecycle.md`
- `governance/update-rules.md`
- `governance/command_semantics.md`
- `docs/governance/lifecycle-status-rule.md`
- `governance/repository-structure-and-naming-governance.md`
- `governance/research-integrity.md`

---

## Canonical Lifecycle v0.1

```text
Candidate
↓
Audit
↓
Register
↓
Freeze
↓
Canon
↓
Archive
```

This is the canonical repository lifecycle for VCA Repository governance unless a specific subsystem defines a stricter process.

---

## Status Definitions

### Candidate

A proposed idea, structure, term, module, workflow, theory, or revision under consideration.

Candidate items are not stable and should not be treated as reusable system truth.

Candidate items require audit before registration.

---

### Audit

A consistency, conflict, risk, evidence, or governance review process.

Audit can examine:

- definition clarity;
- boundary;
- naming collision;
- existing registry conflict;
- evidence quality;
- reproducibility;
- lifecycle status;
- migration risk.

Audit does not automatically promote an item.

---

### Register

A recorded item, observation, risk, rule, research direction, candidate structure, or working concept.

Register preserves memory and makes future audit possible.

Register does not mean the item is true, final, validated, production-safe, or frozen.

---

### Freeze

A working baseline stable enough to preserve and reuse.

Freeze prevents:

- semantic drift;
- silent mutation;
- context pollution;
- uncontrolled reinterpretation.

Freeze does not equal Canon.

Frozen items may later be reopened, revised, split, deprecated, archived, or promoted.

---

### Canon

A validated reference item with high confidence.

Canon requires stronger evidence than Freeze.

Canon should be rare and must not be used casually.

Canon requires:

- clear boundary;
- long-term consistency;
- no major contradiction with existing Canon;
- reproducible reasoning or evidence;
- resistance to counterexamples;
- governance approval.

---

### Archive

A preserved but inactive, deprecated, superseded, rejected, or historical record.

Archive is not deletion.

Archive exists for traceability.

---

## Command Semantics

### Register

Create or record a new entry.

### Freeze

Request status judgement. The assistant must evaluate whether the correct result is Candidate, Register, Freeze, Canon, Reject, or Reopen.

The user saying "Freeze" is not automatic promotion.

### Canon

Promote to official system truth only when evidence and governance standards are sufficient.

### Audit

Check consistency, conflicts, risks, and governance implications.

### Review

Re-examine existing content.

### Reopen

Return a frozen item to active research.

### Refine

Improve wording, structure, or organization without changing core meaning.

### Split

Create separate branches or variants.

### Merge

Combine compatible research streams.

### Archive

Preserve but remove from active use.

### Next

Continue to the next logical step while preserving context continuity.

---

## Promotion Rules

### Register Requirement

Register requires:

- clear context;
- reason for preservation;
- rough boundary;
- relationship to existing records where known.

---

### Freeze Requirement

Freeze requires:

- stable definition;
- boundary;
- practical reuse value;
- reduced terminology conflict;
- enough evidence or repeated use to justify preserving as a baseline.

---

### Canon Requirement

Canon requires:

- stronger validation than Freeze;
- counterexample resistance;
- clear governance boundary;
- reproducibility or independent verification when applicable.

---

## Integrity Rules

### LIFE-R01｜No Silent Mutation

Existing frozen or canonized definitions must not be silently rewritten.

Changes require a new versioned entry, explicit revision note, or audit record.

---

### LIFE-R02｜Freeze Is Not Canon

Freeze stabilizes a working version.

Canon validates a system truth.

They must not be merged.

---

### LIFE-R03｜Research Hypotheses Must Not Self-Promote

Research hypotheses must not silently promote themselves into Freeze or Canon.

---

### LIFE-R04｜Evidence Before Score

No formal score may be treated as evidence unless a measurement protocol exists.

Observation language must remain separate from measurement language.

---

### LIFE-R05｜Phenomenon Validation ≠ Naming Validation

Observed phenomenon does not automatically validate terminology.

Naming must pass boundary and collision audit.

---

### LIFE-R06｜Client Work Boundary

Client project contents should not be added into VCA registers automatically.

Only generalizable cautions, abstracted lessons, or non-proprietary findings may be recorded.

---

### LIFE-R07｜Batch Operation Discipline

Batch operations are allowed only when each item keeps its own:

- ID;
- status;
- RFC or source record;
- audit;
- boundary;
- risk;
- source reference.

Freeze decisions remain item-by-item.

---

## Relationship to Existing Files

This file consolidates lifecycle semantics but does not yet supersede the source records.

Recommended future step:

- audit source records against this file;
- decide which become redirect / reference / archive;
- update INDEX.md after any status change.

---

## Decision

GOV-LIFE-001 establishes a single lifecycle governance consolidation baseline.

Status: Register

Not Freeze: source records still need reconciliation and possible alias handling.

---

## Next Recommended Work

1. `GOV-NGS-001｜Namespace Governance Consolidation`
2. `HSD-AUDIT-ROOT-001｜Original HSD Definition Audit`
3. README transitional folder update
