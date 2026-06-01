---
ID: RGA-MIG-004R-F2
Title: V2 Master Index Wave 2 Update
Owner: Governance
Stage: Migration
Type: INDEX
Status: Freeze
Version: 2.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-003R
  - RGA-MIG-003R-F1
  - RGA-MIG-004R
  - RGA-MIG-004R-F1
  - RGA-001
  - RGA-002
  - RGA-003
  - RGA-004
  - RGA-005
  - RGA-006
  - RGA-007
  - RGA-008
Notes: VCARepository_V2 master index after Wave 2 migration, legacy mapping backfill, and Wave 2 review.
---

# VCARepository_V2｜Master Index

## Status

```text
Wave 2 Complete / Freeze
```

## Purpose

This index is the master navigation file for VCARepository_V2.

It records the current V2 folder architecture, governance foundation, completed pilots, Wave 1 migrated systems, Wave 2 migrated systems, legacy mapping status, and remaining migration work.

---

## 1. V2 Lifecycle Folder Architecture

```text
VCARepository_V2
├─ 00_Governance
├─ 01_Registry
├─ 02_Research
├─ 03_Validation
├─ 04_Benchmark
├─ 05_Evidence
├─ 06_Report
├─ 07_Migration
└─ 99_Archive
```

### Folder Roles

```text
00_Governance = rules, governance, repository constitution
01_Registry   = official definitions, boundaries, registry containers
02_Research   = hypotheses, candidates, exploratory records
03_Validation = tests, validations, controlled comparisons
04_Benchmark  = repeatable benchmark cases
05_Evidence   = indexed evidence, outputs, worksheets, visual proof
06_Report     = reports, reviews, audits, summaries
07_Migration  = migration plans, logs, legacy mappings
99_Archive    = deprecated, superseded, rejected, historical, redirects
```

---

## 2. Governance Foundation

Current V2 Governance Foundation:

```text
RGA-001｜Repository Governance Trinity
RGA-002｜Repository Ownership Rule
RGA-003｜Folder Placement Rule
RGA-004｜Naming Convention Standard
RGA-005｜Repository Taxonomy Architecture
RGA-006｜Repository V2 Migration Plan
RGA-007｜Repository Document Metadata Standard
RGA-008｜Registry Container Architecture
```

Location:

```text
00_Governance/
```

---

## 3. Registry Container Architecture

V2 uses RGA-008 as default registry structure:

```text
01_Registry/{Owner}/
├─ {OWNER}-DEF-###
├─ {OWNER}-BND-###
├─ {OWNER}-USE-###   optional
└─ {OWNER}-REG-###
```

Meaning:

```text
DEF = What is it?
BND = What is it NOT?
USE = How is it used?
REG = Official identity container
```

REG must not become a fat document containing all definitions, boundaries, use rules, validations, and evidence.

---

## 4. Completed Pilot Systems

The following pilot systems validated V2 structure before Wave 1:

```text
XF
HSD
SRA
```

Pilot review:

```text
06_Report/RGA-MIG-002R.md
```

---

## 5. Wave 1 Migration Status

Wave 1 status:

```text
Completed / Freeze
```

Wave 1 review:

```text
07_Migration/RGA-MIG-003R.md
```

Legacy mapping backfill:

```text
07_Migration/Legacy-Mapping/RGA-MIG-003R-F1-Wave1-Legacy-Mapping.md
```

---

## 6. Wave 1A｜BSD

```text
01_Registry/BSD/
├─ BSD-DEF-001.md
├─ BSD-BND-001.md
└─ BSD-REG-001.md
```

Status:

```text
Register
```

Deferred:

```text
BSD-USE-001
```

Reason:

```text
Awaiting BSD validation / operational level audit.
```

---

## 7. Wave 1B｜VCAVS / VCL

### VCL Records

```text
01_Registry/VCAVS/
├─ VCL-DEF-001.md
├─ VCL-BND-001.md
├─ VCL-CAT-001.md
├─ VCL-CODE-001.md
└─ VCL-REG-001.md
```

### VCAVS Records

```text
01_Registry/VCAVS/
├─ VCAVS-DEF-001.md
├─ VCAVS-BND-001.md
├─ VCAVS-PKG-001.md
└─ VCAVS-REG-001.md
```

Identity rule:

```text
VCL = Execution Layer / Concrete visual command content
VCAVS = Package Layer / Reusable mapping preset
```

---

## 8. Wave 1C｜Character Registry Core

```text
01_Registry/Character/
├─ README.md
├─ CHAR-DEF-001.md
├─ CHAR-BND-001.md
├─ CHAR-HIER-001.md
├─ CHAR-ANCHOR-FACIAL-001.md
├─ CHAR-SCHEMA-002.md
└─ CHAR-REG-001.md
```

Version rule:

```text
v0.1 = Freeze baseline / not Canon
v0.2 = Register-level schema direction / not Freeze
```

Character cases and image evidence were not migrated in Wave 1.

---

## 9. Wave 1D｜Governance Atomic Records

```text
00_Governance/GOV-TRUTH-001.md
00_Governance/GOV-SCORE-001.md
00_Governance/GOV-MUTATION-001.md
00_Governance/GOV-REPO-VERIFY-001.md
00_Governance/GOV-CANON-001.md
00_Governance/GOV-CLIENT-001.md
00_Governance/GOV-HUMILITY-001.md
00_Governance/GOV-ERROR-001.md
```

Purpose:

```text
research integrity
evidence discipline
repository ethics
truth behavior
client isolation
error handling
```

---

## 10. Wave 2 Migration Status

Wave 2 status:

```text
Completed / Freeze
```

Wave 2 review:

```text
07_Migration/RGA-MIG-004R.md
```

Wave 2 legacy mapping backfill:

```text
07_Migration/Legacy-Mapping/RGA-MIG-004R-F1-Wave2-Legacy-Mapping.md
```

---

## 11. Wave 2A｜PGS Staged Migration

PGS was migrated across multiple lifecycle layers instead of being collapsed into one fat registry file.

### Registry Layer

```text
01_Registry/PGS/
├─ PGS-DEF-001.md
├─ PGS-BND-001.md
├─ PGS-FOUNDATION-001.md
└─ PGS-REG-001.md
```

### Research Layer

```text
02_Research/PGS/
├─ PGS-OR-001.md
├─ PGS-RO-001.md
├─ PGS-PD-001.md
├─ PGS-PFC-001.md
├─ PGS-FAM-001.md
└─ PGS-AIF-001.md
```

### Validation Layer

```text
03_Validation/PGS/
├─ PGS-VAL-000.md
├─ PGS-VAL-001.md
├─ PGS-VAL-002.md
├─ PGS-VAL-003.md
├─ PGS-ECV-001.md
├─ PGS-PFCV-001.md
├─ PGS-FIELD-001.md
├─ PGS-FAIL-001.md
├─ PGS-TPV-001.md
└─ PGS-SCORE-001.md
```

### Evidence Layer

```text
05_Evidence/PGS/
├─ PGS-EVD-TEMPLATE-001.md
├─ PGS-WORKSHEET-TEMPLATE-001.md
├─ PGS-FAIL-LOG-TEMPLATE-001.md
├─ PGS-OBSERVER-RESPONSE-TEMPLATE-001.md
├─ PGS-EVD-PILOT-001.md
└─ PGS-EVD-001-standalone-pattern-field-quantification-worksheet.md
```

Boundary:

```text
PGS is not Canon.
Presence is not solved.
Presence cannot be directly scored without validated method.
```

---

## 12. Wave 2B｜VPB / VPOS

### VPB Records

```text
01_Registry/VPB/
├─ VPB-DEF-001.md
├─ VPB-BND-001.md
├─ VPB-HUM-001.md
├─ VPB-REG-001.md
└─ VPB-VPOS-REL-001.md
```

### VPOS Records

```text
01_Registry/VPOS/
├─ VPOS-DEF-001.md
├─ VPOS-BND-001.md
└─ VPOS-REG-001.md
```

Relationship:

```text
PGS = Why Presence happens
VPB = What the observer should perceive
VPOS = How the visual world is operated
VCA = How the visual result is controlled
```

Boundary:

```text
VPB and VPOS may work together, but they must not be merged.
```

---

## 13. Wave 2C｜Benchmark Migration Architecture and SRA Pilot

Benchmark migration architecture:

```text
07_Migration/RGA-MIG-004C.md
07_Migration/RGA-MIG-004C-R.md
```

SRA benchmark pilot:

```text
04_Benchmark/SRA/
├─ SRA-BM-01-seaside-golden-hour.md
├─ SRA-BM-CAND-002A-cinema-beach-walk-hair-shape-priority.md
└─ SRA-PG-02-daylight-shape-recovery.md
```

Benchmark legacy mapping:

```text
07_Migration/Legacy-Mapping/RGA-MIG-004C-F1-Benchmark-Legacy-Mapping.md
```

Layer distinction:

```text
04_Benchmark = repeatable case / scenario / expected observation
03_Validation = test method / protocol
05_Evidence = actual output / worksheet / observer response / visual proof
01_Registry = system identity / boundary
```

---

## 14. Wave 2D｜Evidence Indexing Strategy

Strategy record:

```text
07_Migration/RGA-MIG-004D.md
```

Evidence placement rule:

```text
05_Evidence/{Owner}/
```

Required evidence links:

```text
LinkedRegistry
LinkedResearch
LinkedValidation
LinkedBenchmark
LinkedReport
```

Evidence without links is not valid V2 evidence.

---

## 15. Wave 2E｜Archive Policy and First Archive Pilot

Archive policy:

```text
07_Migration/RGA-MIG-004E.md
07_Migration/RGA-MIG-004E-R.md
```

Archive folders:

```text
99_Archive/Deprecated/
99_Archive/Superseded/
99_Archive/Rejected/
99_Archive/Historical/
99_Archive/Legacy-Redirects/
```

First archive pilot:

```text
99_Archive/Historical/SRA-HIST-001-semi-real-anime-sra-family-candidate.md
```

Core rule:

```text
Archive does not mean deletion.
No deletion without archive.
```

---

## 16. Active Migration Documents

### Wave 1

```text
07_Migration/RGA-MIG-003.md
07_Migration/RGA-MIG-003A.md
07_Migration/RGA-MIG-003B.md
07_Migration/RGA-MIG-003C.md
07_Migration/RGA-MIG-003D.md
07_Migration/RGA-MIG-003E.md
07_Migration/RGA-MIG-003F.md
07_Migration/RGA-MIG-003G.md
07_Migration/RGA-MIG-003H.md
07_Migration/RGA-MIG-003R.md
07_Migration/Legacy-Mapping/RGA-MIG-003R-F1-Wave1-Legacy-Mapping.md
```

### Wave 2

```text
07_Migration/RGA-MIG-004.md
07_Migration/RGA-MIG-004A.md
07_Migration/RGA-MIG-004A-R.md
07_Migration/RGA-MIG-004B.md
07_Migration/RGA-MIG-004B-R.md
07_Migration/RGA-MIG-004C.md
07_Migration/RGA-MIG-004C-R.md
07_Migration/RGA-MIG-004D.md
07_Migration/RGA-MIG-004E.md
07_Migration/RGA-MIG-004E-R.md
07_Migration/RGA-MIG-004R.md
07_Migration/Legacy-Mapping/RGA-MIG-004R-F1-Wave2-Legacy-Mapping.md
```

---

## 17. Exclusions Still Active

The following are not yet fully migrated or completed:

```text
Large-scale evidence migration
Actual PGS observer evidence runs
SRA visual evidence pilot
Full VPOS operational architecture
Further benchmark families beyond first SRA pilot
Client project material
Unresolved historical candidates not yet archived
```

Client material remains protected by:

```text
00_Governance/GOV-CLIENT-001.md
```

---

## 18. Recommended Next Step

Do not begin uncontrolled bulk migration.

Recommended next item:

```text
RGA-MIG-005｜Wave 3 Migration Plan
```

Candidate Wave 3 focus:

```text
SRA visual evidence pilot
PGS minimal valid dataset pilot
VPOS workflow / interface / deployment architecture
Additional benchmark family migration
Evidence record pilots beyond PGS
V2 index maintenance and dashboard planning
```

---

## 19. Master Decision

```text
RGA-MIG-004R-F2｜V2 Master Index Wave 2 Update
Status: Freeze
```

VCARepository_V2 now has a Wave 2 updated master index and is ready for Wave 3 planning.
