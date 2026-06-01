---
ID: VPOS-REG-001
Title: VPOS Registry Entry
Owner: VPOS
Stage: Registry
Type: REG
Status: Freeze Candidate
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Definition: VPOS-DEF-001
Boundary: VPOS-BND-001
Related:
  - VPOS-DEF-001
  - VPOS-BND-001
  - RGA-MIG-004B
  - VPB-REG-001
  - PGS-REG-001
  - VCAVS-REG-001
  - CHAR-REG-001
SourcePath:
  - registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
  - registry/vpb/REVISION-VPB-VPOS-01_Perception_vs_Visual_Operating_Definition.md
Notes: VPOS registry container. VPB is intentionally excluded and should remain perception blueprint layer.
---

# VPOS-REG-001｜VPOS Registry Entry

## Registry Identity

VPOS = Visual operating system for executing perception blueprints.

## Linked Definition

VPOS-DEF-001

## Linked Boundary

VPOS-BND-001

## Registry Scope

VPOS records the official V2 identity of the visual operating layer that translates perception blueprints into visual system, workflow, production structure, deployment logic, and client-safe packages.

## Relationship Notes

PGS = why Presence happens.

VPB = what the observer should perceive.

VPOS = how the visual world is operated.

VCA = how the visual result is controlled.

## Separation Rule

VPB is not part of this registry container.

VPB should remain the perception-first blueprint layer.

## Governance Note

VPOS must not decide perception intent, replace VPB judgment, replace PGS theory, replace Character Registry identity, replace VCAVS style package layer, or replace SRA shape recovery.
