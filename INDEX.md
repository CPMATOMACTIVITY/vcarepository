# VCA Repository Index

Status: Working Index
Date: 2026-05-31
Repository: CPMATOMACTIVITY/vcarepository

## Purpose

This index provides a navigation layer for the current VCA Repository. GitHub is the primary source of truth. Google Sheets is a secondary index / dashboard and must not replace GitHub registry records.

## Current Primary Records

### Repository Overview

- `README.md` — repository purpose, navigation, core areas, and status language.
- `INDEX.md` — current repository navigation and active baseline summary.

### Systems

- `systems/vca-definition.md` — VCA｜Visual Control Architecture. Status: FREEZE name / working baseline definition.
- `systems/vpb-definition.md` — VPB system definition. Status: Register / not Freeze.
- `systems/pgs-definition.md` — PGS system definition. Status: Register / not Freeze.

### Governance

- `governance/vcl-vcavs-governance.md` — VCL / VCAVS terminology stability, registry add/remove rules, expansion proposal rule, and no silent mutation rule.
- `governance/google-sheets-quota-handling.md` — GitHub-first rule, Google Sheets as index/dashboard, and batch sync policy.
- `governance/archive-policy.md` — archive and inactive-record handling. Status: Register / not Freeze.

### Registry

- `registry/vcl-registry-v0.1.md` — VCL Category Registry and Numbered Code Registry v0.1. Status: FREEZE baseline / not Canon.
- `registry/vcavs-package-registry-v0.1.md` — VCAVS Package Registry v0.1. Status: FREEZE baseline / not Canon.
- `registry/research-hypothesis.md` — PGS research hypotheses. Status: Register / not Freeze.
- `registry/runtime-registry.md` — Runtime registry. Status: Register / not Freeze.
- `registry/anchor-registry.md` — Anchor / Lock registry. Status: Register / not Freeze.
- `registry/character-registry.md` — Character Registry framework. Status: Register / not Freeze. Includes CHAR-ALICE-001 as Register / not Freeze.
- `registry/core-production-knowledge.md` — Core Production Knowledge Registry. Includes ARTIFACT-00001 and FRAMEWORK-00001 as Register / Freeze Candidate.

### RFCs

- `rfcs/RFC-20260531-vpb-definition.md` — VPB Definition RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-pgs-definition.md` — PGS Definition RFC. Status: Candidate; audited to Register with research hypothesis separation.
- `rfcs/RFC-20260531-runtime-registry.md` — Runtime Registry RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-anchor-registry.md` — Anchor Registry RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-character-registry.md` — Character Registry RFC. Status: Candidate; audited to Register framework only.
- `rfcs/RFC-20260531-alice-character-candidate.md` — Alice Character Candidate RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-fish-scale-artifact.md` — Fish Scale Artifact RFC. Status: Candidate; audited to Register / Freeze Candidate.
- `rfcs/RFC-20260531-detail-hierarchy-truth-framework.md` — Detail Hierarchy Truth Framework RFC. Status: Candidate; audited to Register / Freeze Candidate.

### Audits

- `audits/2026-05-31-repository-governance-audit.md` — repository governance audit.
- `audits/2026-05-31-vpb-definition-audit.md` — VPB definition audit.
- `audits/2026-05-31-pgs-definition-audit.md` — PGS definition audit.
- `audits/2026-05-31-vpb-pgs-boundary-audit.md` — VPB / PGS boundary audit.
- `audits/2026-05-31-runtime-registry-audit.md` — Runtime registry audit.
- `audits/2026-05-31-anchor-registry-audit.md` — Anchor registry audit.
- `audits/2026-05-31-character-registry-audit.md` — Character Registry audit.
- `audits/2026-05-31-alice-character-candidate-audit.md` — Alice Character Candidate audit.
- `audits/2026-05-31-fish-scale-artifact-audit.md` — Fish Scale Artifact audit.
- `audits/2026-05-31-detail-hierarchy-truth-framework-audit.md` — Detail Hierarchy Truth Framework audit.

### Templates

- `templates/rfc-template.md` — RFC template.
- `templates/audit-log-template.md` — audit log template.

## Current Frozen Baselines

### VCL

VCL = Visual Command Language.

Frozen baseline categories:

- A｜Cinematic Anime
- B｜Japanese Gravure
- C｜Game SSR
- D｜Pinterest Viral
- E｜Lighting Atmosphere
- F｜Film Simulation
- G｜Composition
- X｜AI Decontamination

### VCAVS

VCAVS = VCA Visual Style = Predefined VCL Package.

Frozen baseline packages:

- VCAVS-00001｜Tokyo Gravure = B5 + E3 + F2 + G2 + X5
- VCAVS-00002｜Japanese Summer Cinema = A1 + E3 + F1 + G3 + X4
- VCAVS-00003｜Anime Gravure Cinema = A3 + B3 + E3 + F2 + G2 + X5
- VCAVS-00004｜Japanese Fashion Editorial = B2 + D1 + F3 + G3 + X4
- VCAVS-00005｜Cinematic Documentary = A4 + E1 + F5 + G1 + X2
- VCAVS-00006｜Tokyo Night Gravure = A5 + B3 + E5 + F4 + G4 + X5
- VCAVS-00007｜Premium SSR Character Poster = C1 + C3 + C4 + D3 + X5
- VCAVS-00008｜Healthy Sexy = B2 + B5 + E1 + F2 + G2 + X3

## Register-Level Records

- VCA system definition baseline
- VPB system definition
- PGS system definition
- Research Hypothesis Registry
- Runtime Registry
- Anchor / Lock Registry
- Character Registry framework
- CHAR-ALICE-001｜Alice
- Archive Policy
- ARTIFACT-00001｜Fish Scale Artifact
- FRAMEWORK-00001｜Detail Hierarchy Truth Framework

## Freeze Candidate Records

- ARTIFACT-00001｜Fish Scale Artifact
- FRAMEWORK-00001｜Detail Hierarchy Truth Framework

## Working Boundary

```text
PGS
↓
VPB
↓
VCA
↓
Artwork / Generation
```

Status: Register / not Freeze.

N Layer is not reclassified by the current boundary audit.

## Governance Summary

```text
Candidate → Audit → Register → Freeze → Canon → Archive
```

Frozen names, definitions, boundaries, mappings, status, and governance rules must not be changed silently.

Research hypotheses must not silently promote themselves into Freeze or Canon.

Individual character entries require separate Candidate / RFC and audit before registration.

## Next Recommended Work

1. Create RFC for Commercial Delivery Failure Rule.
2. Create RFC for HSD Research.
3. Create RFC for HF Research.
4. Sync GitHub records to Google Sheets using batch update only.
