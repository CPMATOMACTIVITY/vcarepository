# FS-MIG-001｜SRA Benchmark Folder Consolidation

Status: Register
Date: 2026-06-01
Type: Controlled Migration Record
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, FS-ALIAS-001
Related Audit: CONTENT-AUDIT-001

---

## Purpose

Pilot migration for SRA benchmark consolidation.

This migration consolidates SRA benchmark records from legacy split folders:

```text
benchmarks/
SRA/benchmarks/
```

into canonical benchmark location:

```text
04_Benchmarks/SRA/
```

This is the first controlled folder cleanup pilot under the new repository folder governance.

---

## Migration Policy

This migration follows:

```text
No migration without alias.
No deletion without archive.
No rename without trace.
```

Legacy files are replaced with redirect stubs, not deleted.

---

## Migration Table

| Old Path | New Canonical Path | Status |
|---|---|---|
| `benchmarks/SRA-BM-01-seaside-golden-hour.md` | `04_Benchmarks/SRA/SRA-BM-01-seaside-golden-hour.md` | Redirect after copy |
| `benchmarks/SRA-PG-01-premium-graphic-recovery.md` | `04_Benchmarks/SRA/SRA-PG-01-premium-graphic-recovery.md` | Redirect after copy |
| `benchmarks/SRA-PG-02-daylight-shape-recovery.md` | `04_Benchmarks/SRA/SRA-PG-02-daylight-shape-recovery.md` | Redirect after copy |
| `benchmarks/SRA-PG-02R2-shape-dominance-overshoot.md` | `04_Benchmarks/SRA/SRA-PG-02R2-shape-dominance-overshoot.md` | Redirect after copy |
| `SRA/benchmarks/SRA-BM-CAND-002A_Cinema_Beach_Walk_Hair_Shape_Priority.md` | `04_Benchmarks/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md` | Redirect after copy |

---

## Canonical Folder

```text
04_Benchmarks/SRA/
```

This folder is intended to hold SRA benchmark records only.

It should not contain:

- SRA registry definitions;
- audits;
- general theory notes;
- generated image assets unless explicitly indexed;
- runtime definitions.

---

## Notes

This migration is intentionally small in scope.

It should validate the practical workflow for:

1. creating canonical copies;
2. keeping redirect stubs;
3. updating INDEX.md;
4. preserving traceability.

If this pilot succeeds, the same pattern can later be used for governance, registry recovery audits, and theory records.

---

## Decision

SRA benchmark consolidation pilot approved and executed as a controlled migration record.

Status: Register

Not Freeze: migration policy may still evolve after pilot review.
