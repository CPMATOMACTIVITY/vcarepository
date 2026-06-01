---
ID: RGA-MIG-004R-F1
Title: Wave 2 Legacy Mapping Backfill
Owner: Governance
Stage: Migration
Type: MAP
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004R
  - RGA-MIG-004A
  - RGA-MIG-004A-R
  - RGA-MIG-004B
  - RGA-MIG-004B-R
  - RGA-MIG-004C-F1
  - RGA-MIG-004D
  - RGA-MIG-004E-R
Notes: Centralized legacy-to-V2 mapping for Wave 2 migrated records. This file does not delete or replace V1 sources.
---

# RGA-MIG-004R-F1｜Wave 2 Legacy Mapping Backfill

## Status

Register

## Purpose

This file backfills a centralized V1-to-V2 mapping for Wave 2 migration records.

Wave 2 created records across PGS, VPB, VPOS, Benchmark, Evidence, and Archive layers. This file provides a single searchable migration map.

---

## Mapping Rule

```yaml
V1_Source:
V2_Destination:
Owner:
Stage:
Status:
MigrationDecision:
Notes:
```

---

# Wave 2A｜PGS Registry / Research / Validation / Evidence

## PGS Registry Foundation

```yaml
V1_Source:
  - registry/pgs/AUDIT-RECOVERY-03_PGS_Foundation_Recovery.md
  - registry/pgs/AUDIT-RECOVERY-06_PGS_Validation_Program_Recovery.md
V2_Destination:
  - VCARepository_V2/01_Registry/PGS/PGS-DEF-001.md
  - VCARepository_V2/01_Registry/PGS/PGS-BND-001.md
  - VCARepository_V2/01_Registry/PGS/PGS-FOUNDATION-001.md
  - VCARepository_V2/01_Registry/PGS/PGS-REG-001.md
Owner: PGS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated PGS identity, boundary, and foundation baseline as registry container records.
Notes: PGS is not Canon. Research candidates and validation protocols remain separated from Registry.
```

## PGS Research Candidates

```yaml
V1_Source: registry/pgs/AUDIT-RECOVERY-03_PGS_Foundation_Recovery.md
V2_Destination:
  - VCARepository_V2/02_Research/PGS/PGS-OR-001.md
  - VCARepository_V2/02_Research/PGS/PGS-RO-001.md
  - VCARepository_V2/02_Research/PGS/PGS-PD-001.md
  - VCARepository_V2/02_Research/PGS/PGS-PFC-001.md
  - VCARepository_V2/02_Research/PGS/PGS-FAM-001.md
  - VCARepository_V2/02_Research/PGS/PGS-AIF-001.md
Owner: PGS
Stage: Research
Status: Register
MigrationDecision: Migrated Register-level PGS candidate mechanisms and research directions into 02_Research/PGS.
Notes: These are not Registry foundation, Freeze, or Canon claims.
```

## PGS Validation Program

```yaml
V1_Source: registry/pgs/AUDIT-RECOVERY-06_PGS_Validation_Program_Recovery.md
V2_Destination:
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-000.md
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-002.md
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-003.md
  - VCARepository_V2/03_Validation/PGS/PGS-ECV-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-PFCV-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-FIELD-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-FAIL-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-TPV-001.md
  - VCARepository_V2/03_Validation/PGS/PGS-SCORE-001.md
Owner: PGS
Stage: Validation
Status: Mixed Freeze / Register
MigrationDecision: Migrated validation program, observer tests, field tests, counterexample testing, third-party verification, and scoring boundary into 03_Validation/PGS.
Notes: Validation protocols are not evidence outputs.
```

## PGS Evidence Templates and First Evidence Pilot

```yaml
V1_Source:
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-000.md
  - VCARepository_V2/03_Validation/PGS/PGS-PFCV-001.md
  - tests/worksheets/PGS-WORKSHEET-001-standalone-pattern-field-quantification.md
V2_Destination:
  - VCARepository_V2/05_Evidence/PGS/PGS-EVD-TEMPLATE-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-WORKSHEET-TEMPLATE-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-FAIL-LOG-TEMPLATE-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-OBSERVER-RESPONSE-TEMPLATE-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-EVD-PILOT-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-EVD-001-standalone-pattern-field-quantification-worksheet.md
Owner: PGS
Stage: Evidence
Status: Register
MigrationDecision: Created evidence metadata and worksheet indexing structure; indexed first worksheet source as evidence pilot.
Notes: No actual observer response, worksheet result, image evidence, or Presence score was migrated.
```

---

# Wave 2B｜VPB / VPOS

## VPB Registry Container

```yaml
V1_Source:
  - systems/vpb-definition.md
  - registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
  - registry/vpb/REVISION-VPB-VPOS-01_Perception_vs_Visual_Operating_Definition.md
V2_Destination:
  - VCARepository_V2/01_Registry/VPB/VPB-DEF-001.md
  - VCARepository_V2/01_Registry/VPB/VPB-BND-001.md
  - VCARepository_V2/01_Registry/VPB/VPB-HUM-001.md
  - VCARepository_V2/01_Registry/VPB/VPB-REG-001.md
Owner: VPB
Stage: Registry
Status: Freeze Candidate / Freeze mixed
MigrationDecision: Migrated VPB as perception-first world design blueprint with separate human value layer.
Notes: VPB is not VPOS, direct image generation, concrete style execution, or PGS theory itself.
```

## VPOS Registry Container

```yaml
V1_Source:
  - registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
  - registry/vpb/REVISION-VPB-VPOS-01_Perception_vs_Visual_Operating_Definition.md
V2_Destination:
  - VCARepository_V2/01_Registry/VPOS/VPOS-DEF-001.md
  - VCARepository_V2/01_Registry/VPOS/VPOS-BND-001.md
  - VCARepository_V2/01_Registry/VPOS/VPOS-REG-001.md
Owner: VPOS
Stage: Registry
Status: Freeze Candidate
MigrationDecision: Migrated VPOS as visual operating system for executing perception blueprints.
Notes: VPOS is not VPB and does not decide perception intent.
```

## VPB / VPOS Relationship Record

```yaml
V1_Source:
  - registry/vpb/REVISION-VPB-VPOS-01_Perception_vs_Visual_Operating_Definition.md
  - registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VPB/VPB-VPOS-REL-001.md
Owner: VPB
Stage: Registry
Status: Freeze Candidate
MigrationDecision: Created dedicated relationship record for PGS / VPB / VPOS / VCA chain.
Notes: VPB and VPOS may work together but must not be merged.
```

---

# Wave 2C｜Benchmark

## Benchmark Architecture and SRA Pilot

```yaml
V1_Source:
  - 04_Benchmarks/SRA/INDEX.md
  - audits/FS-MIG-001-benchmark-folder-consolidation.md
  - 04_Benchmarks/SRA/SRA-BM-01-seaside-golden-hour.md
  - 04_Benchmarks/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
  - 04_Benchmarks/SRA/SRA-PG-02-daylight-shape-recovery.md
V2_Destination:
  - VCARepository_V2/07_Migration/RGA-MIG-004C.md
  - VCARepository_V2/04_Benchmark/SRA/SRA-BM-01-seaside-golden-hour.md
  - VCARepository_V2/04_Benchmark/SRA/SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
  - VCARepository_V2/04_Benchmark/SRA/SRA-PG-02-daylight-shape-recovery.md
  - VCARepository_V2/07_Migration/RGA-MIG-004C-1.md
  - VCARepository_V2/07_Migration/RGA-MIG-004C-R.md
  - VCARepository_V2/07_Migration/Legacy-Mapping/RGA-MIG-004C-F1-Benchmark-Legacy-Mapping.md
Owner: Governance / SRA
Stage: Benchmark / Migration
Status: Mixed Register / Freeze
MigrationDecision: Migrated first SRA benchmark pilot into V2 benchmark layer and created benchmark legacy mapping.
Notes: Benchmark records preserve source status and do not contain raw evidence dumps.
```

---

# Wave 2D｜Evidence Strategy

## Evidence Indexing Strategy

```yaml
V1_Source:
  - VCARepository_V2/05_Evidence/PGS/PGS-EVD-TEMPLATE-001.md
  - VCARepository_V2/05_Evidence/PGS/PGS-EVD-PILOT-001.md
V2_Destination: VCARepository_V2/07_Migration/RGA-MIG-004D.md
Owner: Governance
Stage: Migration
Status: Register
MigrationDecision: Created cross-system evidence indexing strategy based on PGS evidence pilot.
Notes: No actual evidence records migrated in this strategy file.
```

---

# Wave 2E｜Archive

## Archive Policy and First Pilot

```yaml
V1_Source:
  - audits/2026-05-31-sra-family-rfc-audit.md
  - rfcs/RFC-20260531-sra-family.md
  - registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md
V2_Destination:
  - VCARepository_V2/07_Migration/RGA-MIG-004E.md
  - VCARepository_V2/99_Archive/Historical/SRA-HIST-001-semi-real-anime-sra-family-candidate.md
  - VCARepository_V2/07_Migration/RGA-MIG-004E-R.md
Owner: Governance / SRA
Stage: Archive / Migration
Status: Register / Freeze mixed
MigrationDecision: Established archive policy and archived historical SRA semi-real anime candidate route as Historical, not rejected or deleted.
Notes: Current active SRA identity remains Shape Recovery Architecture.
```

---

# Wave 2 Review Mapping

```yaml
V1_Source: VCARepository_V2/07_Migration/RGA-MIG-004.md
V2_Destination:
  - VCARepository_V2/07_Migration/RGA-MIG-004R.md
  - VCARepository_V2/07_Migration/Legacy-Mapping/RGA-MIG-004R-F1-Wave2-Legacy-Mapping.md
Owner: Governance
Stage: Migration
Status: Freeze / Register
MigrationDecision: Wave 2 review completed and centralized mapping backfilled.
Notes: V2 master index update remains next follow-up.
```

---

## Remaining Follow-up

```text
RGA-MIG-004R-F2｜V2 Master Index Wave 2 Update
RGA-MIG-005｜Wave 3 Migration Plan
```

## Governance Rule

This mapping does not delete V1 sources.

Source files remain traceable until explicit archive or redirect decisions are made.
