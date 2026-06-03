---
ID: RGA-MIG-005D-5C-2-F1
Title: SRA-BM-CAND-003R2 Legacy Mapping
Owner: Governance
Stage: Migration
Type: MAP
Status: Register
Version: 1.0
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005D-5C
  - RGA-MIG-005D-5C-2
  - SRA-BM-CAND-003R2
  - SRA-BM-CAND-003R3
  - SRA-REG-001
  - XF-REG-001
  - VCAVS-REG-001
  - GOV-MUTATION-001
  - GOV-CANON-001
Notes: Legacy-to-V2 mapping for decomposed SRA-BM-CAND-003R2 benchmark candidate. No deletion or status promotion.
---

# RGA-MIG-005D-5C-2-F1｜SRA-BM-CAND-003R2 Legacy Mapping

## Status

Register

## Purpose

This file records the legacy-to-V2 mapping for the decomposed benchmark candidate:

```text
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
```

It preserves traceability from the original dense SRA-BM-CAND-003 source into the V2 benchmark layer.

---

## Mapping Summary

```yaml
RecordID: SRA-BM-CAND-003R2
Title: Hair Mass Priority Pass
Owner: SRA
Stage: Benchmark
Type: BM
Status: Candidate+
```

---

## Source / Destination Paths

### Original Dense Source

```text
registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
```

### Source Segment

```text
SRA-BM-CAND-003R2｜Hair Mass Priority Pass
```

### V2 Destination

```text
VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
```

---

## Mapping Rule

```yaml
V1_Source: registry/sra/SRA-BM-CAND-003_summer_resort_hair_fabric_xf5.md
SourceSegment: SRA-BM-CAND-003R2｜Hair Mass Priority Pass
V2_Destination: VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-003R2-hair-mass-priority-pass.md
Owner: SRA
Stage: Benchmark
Type: BM
Status: Candidate+
MigrationDecision: Migrated as second decomposed benchmark candidate from SRA-BM-CAND-003 family.
Notes: Source record remains dense legacy source. Do not delete or treat remaining source segments as migrated.
```

---

## Decomposition Context

SRA-BM-CAND-003 is not migrated as one file because it contains:

```text
SRA benchmark candidates
XF5 / XF7 validation or evidence notes
ranking notes
failure / comparison references
VCAVS Premium Graphic risk notes
provisional scores
```

This mapping only covers the R2 SRA benchmark segment.

It does not cover:

```text
R3｜Fabric Shape Priority + XF5 Fish Scale Prevention
XF5-ISO-01｜Fish Scale Prevention Isolation Test
XF7-HS-01A / XF7-HS-01B
Ranking summary
R1 failure / comparison reference
ZL1 / ZL2 beach chair variants
```

Note:

```text
R3 already has its own V2 benchmark and legacy mapping.
```

---

## Governance Boundaries

This mapping does not:

```text
1. Delete the dense source file.
2. Promote R2 to Freeze.
3. Promote R2 to Canon.
4. Treat R2 as fabric / fish-scale endpoint.
5. Treat the full SRA-BM-CAND-003 family as migrated.
6. Convert R2 into XF validation proof.
7. Treat provisional reference scores as validated scores.
```

---

## Future Archive / Redirect Decision

The source file should remain available until all relevant segments are decomposed and mapped.

Current decision:

```text
Keep dense source file traceable.
Do not delete.
Do not mutate silently.
```

---

## Final Decision

```text
RGA-MIG-005D-5C-2-F1｜SRA-BM-CAND-003R2 Legacy Mapping
Result: PASS
Status: Register
```

SRA-BM-CAND-003R2 legacy mapping is complete.

Recommended next item:

```text
RGA-MIG-005D-5C-XF｜Route XF5 / XF7 Findings Audit
```
