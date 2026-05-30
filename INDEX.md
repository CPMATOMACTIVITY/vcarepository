# VCA Repository Index

Status: Working Index
Date: 2026-05-31
Repository: CPMATOMACTIVITY/vcarepository

## Purpose

This index provides a navigation layer for the current VCA Repository. GitHub is the primary source of truth. Google Sheets is a secondary index / dashboard and must not replace GitHub registry records.

## Current Primary Records

### Repository Overview

- `README.md` — repository purpose, core areas, and status language.

### Governance

- `governance/vcl-vcavs-governance.md` — VCL / VCAVS terminology stability, registry add/remove rules, expansion proposal rule, and no silent mutation rule.
- `governance/google-sheets-quota-handling.md` — GitHub-first rule, Google Sheets as index/dashboard, and batch sync policy.

### Registry

- `registry/vcl-registry-v0.1.md` — VCL Category Registry and Numbered Code Registry v0.1. Status: FREEZE baseline / not Canon.
- `registry/vcavs-package-registry-v0.1.md` — VCAVS Package Registry v0.1. Status: FREEZE baseline / not Canon.

## Current Frozen Baselines

### VCL

VCL = Visual Command Language.

VCL is the execution command layer inside VCA. VCAVS packages call VCL codes; VCL codes perform concrete visual control.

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

VCAVS is a fast-access package layer for reusable VCL mappings. It is not visual language itself, not long prompt, not runtime, not character DNA, not presence, and not worldbuilding.

Frozen baseline packages:

- VCAVS-00001｜Tokyo Gravure = B5 + E3 + F2 + G2 + X5
- VCAVS-00002｜Japanese Summer Cinema = A1 + E3 + F1 + G3 + X4
- VCAVS-00003｜Anime Gravure Cinema = A3 + B3 + E3 + F2 + G2 + X5
- VCAVS-00004｜Japanese Fashion Editorial = B2 + D1 + F3 + G3 + X4
- VCAVS-00005｜Cinematic Documentary = A4 + E1 + F5 + G1 + X2
- VCAVS-00006｜Tokyo Night Gravure = A5 + B3 + E5 + F4 + G4 + X5
- VCAVS-00007｜Premium SSR Character Poster = C1 + C3 + C4 + D3 + X5
- VCAVS-00008｜Healthy Sexy = B2 + B5 + E1 + F2 + G2 + X3

## Governance Summary

### Status Flow

```text
Candidate → Audit → Register → Freeze → Canon → Archive
```

### No Silent Mutation

Frozen names, definitions, boundaries, mappings, status, and governance rules must not be changed silently. Any change requires a versioned candidate and audit trail.

### Expansion Rule

Atlas / Alice may propose new VCL codes or VCAVS packages when recurring visual patterns, tested combinations, project needs, or registry gaps appear. Proposal does not mean automatic registration.

## Current Completeness

### Strong / Operational

- VCAVS / VCL terminology separation
- VCL category and numbered code baseline
- VCAVS package baseline
- VCL / VCAVS expansion governance
- GitHub-first repository policy

### Partial / Needs Expansion

- VCA system definition records
- VPB system definition records
- PGS system definition records
- Runtime registry
- Lock registry
- Research hypothesis registry
- Audit log templates
- RFC / revision templates
- Google Sheets synchronization rows

## Next Recommended Work

1. Add `systems/vca-definition.md` for VCA = Visual Control Architecture.
2. Add `systems/vpb-definition.md` and `systems/pgs-definition.md` after audit.
3. Add `templates/rfc-template.md` and `templates/audit-log-template.md`.
4. Sync GitHub records to Google Sheets using batch update only.
5. Continue adding registry records only through Candidate → Audit → Register → Freeze.
