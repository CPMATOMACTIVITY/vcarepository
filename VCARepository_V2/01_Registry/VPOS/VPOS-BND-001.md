---
ID: VPOS-BND-001
Title: VPOS Boundary
Owner: VPOS
Stage: Registry
Type: BND
Status: Freeze Candidate
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - VPOS-DEF-001
  - VPOS-REG-001
  - VPB-REG-001
  - VCAVS-REG-001
  - CHAR-REG-001
  - PGS-REG-001
SourcePath:
  - registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
  - registry/vpb/REVISION-VPB-VPOS-01_Perception_vs_Visual_Operating_Definition.md
---

# VPOS-BND-001｜VPOS Boundary

## VPOS Is Responsible For

- visual systemization
- operational workflow
- production workflow
- interface / deployment logic
- world design execution
- client-safe packaging
- toolchain coordination
- system-to-production translation

## VPOS Is Not Responsible For

- deciding what humans should feel
- replacing VPB perception judgment
- replacing PGS theory
- replacing Character Registry identity layer
- replacing VCAVS style package layer
- replacing SRA shape recovery layer

## Boundary Statement

VPOS executes visual operation.

It does not decide perception intent.

## Relationship Boundary

VPOS may call VCA, VCAVS, SRA, Character Registry, and other execution systems, but it must follow VPB perception intent and governance constraints.
