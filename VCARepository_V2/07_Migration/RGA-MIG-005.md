---
ID: RGA-MIG-005
Title: Wave 3 Migration Plan
Owner: Governance
Stage: Migration
Type: PLAN
Status: Candidate
Version: 0.1
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004R
  - RGA-MIG-004R-F1
  - RGA-MIG-004R-F2
  - RGA-008
  - GOV-TRUTH-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-CLIENT-001
Notes: Wave 3 planning after Wave 2 completion and V2 master index update.
---

# RGA-MIG-005｜Wave 3 Migration Plan

## Status

Candidate

## Purpose

Wave 3 Migration defines the next controlled migration and development wave for VCARepository_V2 after Wave 2 completion.

Wave 3 should move from structural migration into evidence pilots, operational architecture, and broader benchmark / validation expansion while preserving governance constraints.

Wave 3 must not become uncontrolled bulk migration.

---

## Preconditions

Wave 3 may begin only after the following are true:

```text
1. Wave 2 Review is complete.
2. Wave 2 Legacy Mapping Backfill exists.
3. V2 Master Index has been updated for Wave 2.
4. Evidence Indexing Strategy exists.
5. Archive Policy exists.
6. No client project material is migrated without abstraction and approval.
```

Current status:

```text
All planning preconditions satisfied.
Actual Wave 3 work still requires per-item audit or pilot design.
```

---

## Wave 3 Candidate Scope

Recommended Wave 3 focus:

```text
1. SRA Visual Evidence Pilot
2. PGS Minimal Valid Dataset Pilot
3. VPOS Workflow / Interface / Deployment Architecture
4. Additional Benchmark Family Migration
5. Evidence Record Pilots Beyond PGS
6. V2 Index Maintenance / Dashboard Planning
```

---

## Exclusion Rules

Wave 3 must not migrate:

```text
1. Client project contents.
2. Unverified candidate theory as Freeze.
3. Actual observer data without consent / privacy boundary.
4. Visual evidence without metadata.
5. Presence score claims without validated method.
6. VPOS workflow claims as complete architecture without audit.
7. Benchmark outputs into Benchmark records instead of Evidence records.
8. Proprietary production material into public VCA Registry.
```

---

## Wave 3A｜SRA Visual Evidence Pilot

Goal:

```text
Create the first V2 SRA visual evidence record linked to SRA benchmark and SRA registry records.
```

Candidate source:

```text
SRA benchmark output from SRA-BM-CAND-002A or SRA-PG-02 test case.
```

Required links:

```text
LinkedRegistry: SRA-REG-001
LinkedBenchmark: SRA-BM-CAND-002A or SRA-PG-02
LinkedValidation: future SRA validation protocol if available
```

Expected output:

```text
RGA-MIG-005A｜SRA Visual Evidence Pilot
```

Possible V2 destination:

```text
05_Evidence/SRA/SRA-EVD-001.md
```

Boundary:

Evidence record must not claim benchmark success unless the linked test output supports it.

---

## Wave 3B｜PGS Minimal Valid Dataset Pilot

Goal:

```text
Run or design the first minimal valid dataset structure for PGS worksheet evidence.
```

Based on:

```text
PGS-EVD-001
PGS-WORKSHEET-TEMPLATE-001
PGS-PFCV-001
```

Minimal valid dataset:

```text
1 standalone case
3 observer groups
3 observers per group
1 ablation variant
written response evidence
```

Expected output:

```text
RGA-MIG-005B｜PGS Minimal Valid Dataset Pilot
```

Boundary:

Do not collect unnecessary sensitive personal data.

Do not treat the dataset as Presence score validation.

---

## Wave 3C｜VPOS Workflow / Interface / Deployment Architecture

Goal:

```text
Begin defining VPOS as an operational architecture rather than only a registry identity.
```

Questions:

```text
1. What is a VPOS workflow?
2. What is a VPOS interface layer?
3. How does VPOS package VPB into production steps?
4. How does VPOS call VCA / VCAVS / Character Registry / SRA?
5. How does VPOS maintain client-safe boundaries?
```

Expected output:

```text
RGA-MIG-005C｜VPOS Workflow Architecture Draft
```

Possible destination:

```text
02_Research/VPOS/
01_Registry/VPOS/ only after audit
```

Boundary:

VPOS operational design starts as Research / Candidate before Freeze.

---

## Wave 3D｜Additional Benchmark Family Migration

Goal:

```text
Expand benchmark migration beyond the first SRA pilot.
```

Candidate benchmark families:

```text
XF benchmark / validation comparisons
HSD benchmark / hair silence tests
VCAVS package benchmarks
Character Registry identity continuity benchmarks
```

Expected output:

```text
RGA-MIG-005D｜Additional Benchmark Family Migration Plan
```

Boundary:

Do not migrate benchmark families without source mapping and owner identity.

---

## Wave 3E｜Evidence Record Pilots Beyond PGS

Goal:

```text
Test evidence indexing across at least one non-PGS system.
```

Candidate systems:

```text
SRA
XF
HSD
VCAVS
Character Registry
```

Expected output:

```text
RGA-MIG-005E｜Cross-System Evidence Pilot Plan
```

Boundary:

Actual visual outputs must be indexed through evidence metadata and linked to benchmark / validation / registry records.

---

## Wave 3F｜V2 Index Maintenance / Dashboard Planning

Goal:

```text
Plan how V2 index and possible dashboard views should be maintained as records grow.
```

Questions:

```text
1. Should each owner folder have an INDEX.md?
2. Should V2 have a dashboard summary file?
3. Should migration waves update master index automatically after review?
4. Should registry / benchmark / evidence have separate navigation indexes?
```

Expected output:

```text
RGA-MIG-005F｜V2 Index Maintenance Plan
```

Boundary:

Dashboard planning must not replace repository source of truth.

---

## Required Method

Each Wave 3 item should follow:

```text
1. Scope definition
2. Source / evidence check
3. Placement decision
4. Metadata design if needed
5. Pilot execution
6. Review
7. Legacy mapping if migration occurs
8. Master index update if structure changes
```

---

## Success Criteria

Wave 3 is successful if:

```text
1. At least one non-PGS evidence pilot is completed with metadata.
2. PGS minimal dataset pilot is designed or partially executed without false scoring.
3. VPOS operational architecture starts as Research / Candidate, not false Freeze.
4. Additional benchmark migration follows RGA-MIG-004C rules.
5. Evidence records link to Registry / Research / Validation / Benchmark.
6. No client project material is silently migrated.
7. Master index remains usable after Wave 3.
```

---

## Recommended Execution Order

```text
RGA-MIG-005A｜SRA Visual Evidence Pilot
RGA-MIG-005B｜PGS Minimal Valid Dataset Pilot
RGA-MIG-005C｜VPOS Workflow Architecture Draft
RGA-MIG-005D｜Additional Benchmark Family Migration Plan
RGA-MIG-005E｜Cross-System Evidence Pilot Plan
RGA-MIG-005F｜V2 Index Maintenance Plan
RGA-MIG-005R｜Wave 3 Review
```

---

## Final Decision

```text
RGA-MIG-005｜Wave 3 Migration Plan
Status: Candidate
```

Wave 3 planning is ready.

Do not begin Wave 3 execution until the first Wave 3 pilot scope is selected.

Recommended first execution item:

```text
RGA-MIG-005A｜SRA Visual Evidence Pilot
```
