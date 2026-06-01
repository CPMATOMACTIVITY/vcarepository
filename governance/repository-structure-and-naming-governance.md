# Repository Structure and Naming Governance

Status: FREEZE
Date: 2026-06-01

This document records the frozen repository governance rules created from the XF Arc 2 / HSD terminology collision event.

---

## GOV-FS-001｜Repository Folder Structure Governance

Status: FREEZE

### Principle

Concept ≠ Case ≠ Benchmark ≠ Evidence ≠ Governance

Repository content must be classified into the correct layer. Mixing layers is prohibited.

### Standard Repository Structure

```text
VCARepository
├─ 00_Governance
├─ 01_Registry
├─ 02_Research
├─ 03_Cases
├─ 04_Benchmarks
├─ 05_Evidence
├─ 06_Runtime
├─ 07_Archive
└─ 99_Sandbox
```

### Layer Definitions

- `00_Governance` — repository rules, lifecycle, audit protocols, naming systems.
- `01_Registry` — definitions, boundaries, status records.
- `02_Research` — active investigations, candidate theories, open questions.
- `03_Cases` — individual project cases and case studies.
- `04_Benchmarks` — reference benchmarks and visual proof sets.
- `05_Evidence` — audit evidence, validation records, supporting findings.
- `06_Runtime` — execution systems, control layers, operational modules.
- `07_Archive` — retired, superseded, historical materials.
- `99_Sandbox` — temporary experiments and unclassified work.

---

## GOV-FS-002｜File Naming Hierarchy

Status: FREEZE

### Naming Format

```text
[System]-[Type]-[Number]
```

Examples:

```text
XF-BM-001
XF-AUDIT-001
BSD-BM-001
PGS-AUDIT-001
GOV-FS-001
```

### Type Dictionary

- `REG` — Registry Entry
- `AUDIT` — Audit
- `BM` — Benchmark
- `EVD` — Evidence
- `CASE` — Case Study
- `ARC` — Research Arc
- `GOV` — Governance
- `RUNTIME` — Runtime Module
- `CAND` — Candidate
- `FREEZE` — Freeze Record
- `CANON` — Canon Record

---

## GOV-FS-003｜INDEX First Principle

Status: FREEZE

`INDEX.md` is the Single Source of Truth (SSOT).

All Registry, Candidate, Register, Freeze and Canon items must appear in `INDEX.md`.

Any item not tracked in `INDEX.md` is considered Untracked.

Untracked items cannot be treated as Registry, Freeze or Canon content.

---

## GOV-TERM-001｜Terminology Collision Governance

Status: FREEZE

When a newly discovered concept may conflict with an existing term, abbreviation, runtime, registry item or governance entry, a Root Definition Audit must be completed before Register, Freeze or Canon consideration.

Required audit scope:

- Original Definition
- Boundary
- Purpose
- Layer Position
- Historical Usage
- Registry References

---

## GOV-TERM-002｜Phenomenon ≠ Naming

Status: FREEZE

Observed phenomenon does not automatically validate terminology.

Lifecycle:

```text
Phenomenon
↓
Evidence
↓
Boundary
↓
Naming Audit
↓
Register
↓
Freeze
↓
Canon
```

Phenomenon Validation and Naming Validation are separate processes.

---

## GOV-REG-004｜Historical Registry Protection

Status: FREEZE

Before creating any new Registry item, review:

- Existing Registry
- Existing Runtime
- Existing Definitions
- Existing Abbreviations

Priority order:

```text
Reuse before Rename
Audit before Register
Register before Freeze
Freeze before Canon
```

---

## Current Governance Priority

1. `AUDIT-FS-001` — Repository Structure & Naming Audit.
2. `AUDIT-HSD-ROOT-001` — Original HSD Definition Audit.
