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

### Registry

- `registry/vcl-registry-v0.1.md` — VCL Category Registry and Numbered Code Registry v0.1. Status: FREEZE baseline / not Canon.
- `registry/vcavs-package-registry-v0.1.md` — VCAVS Package Registry v0.1. Status: FREEZE baseline / not Canon.
- `registry/research-hypothesis.md` — PGS research hypotheses including Pattern Field, Observer Reconstruction, Presence Distribution, and related caution records. Status: Register / not Freeze.
- `registry/runtime-registry.md` — Runtime registry for current task/state/context layer. Status: Register / not Freeze.
- `registry/anchor-registry.md` — Anchor / Lock registry for stability references. Status: Register / not Freeze.

### RFCs

- `rfcs/RFC-20260531-vpb-definition.md` — VPB Definition RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-pgs-definition.md` — PGS Definition RFC. Status: Candidate; audited to Register with research hypothesis separation.
- `rfcs/RFC-20260531-runtime-registry.md` — Runtime Registry RFC. Status: Candidate; audited to Register.
- `rfcs/RFC-20260531-anchor-registry.md` — Anchor Registry RFC. Status: Candidate; audited to Register.

### Audits

- `audits/2026-05-31-repository-governance-audit.md` — repository governance audit. Status: PASS with required follow-up.
- `audits/2026-05-31-vpb-definition-audit.md` — VPB definition audit. Status: PASS → Register recommended / not Freeze.
- `audits/2026-05-31-pgs-definition-audit.md` — PGS definition audit. Status: PASS → Register recommended / research hypotheses separated / not Freeze.
- `audits/2026-05-31-vpb-pgs-boundary-audit.md` — VPB / PGS boundary audit. Status: PASS → Boundary Register recommended / not Freeze.
- `audits/2026-05-31-runtime-registry-audit.md` — Runtime registry audit. Status: PASS → Register recommended / not Freeze.
- `audits/2026-05-31-anchor-registry-audit.md` — Anchor registry audit. Status: PASS → Register recommended / not Freeze.

### Templates

- `templates/rfc-template.md` — RFC template for new registry items, revisions, deprecations, supersessions, and governance changes.
- `templates/audit-log-template.md` — audit log template for definition, boundary, naming, registry, mapping, governance, risk, and canon review audits.

## Current System Status

### VCA

VCA = Visual Control Architecture.

Status: FREEZE name / working baseline definition.

VCA is the visual control architecture for AI-assisted image generation and visual production. It manages how a subject, character, civilization, world, or concept is translated into stable visual output through identity control, style-package access, visual command execution, runtime context, and quality risk control.

### VPB

Status: Register / not Freeze.

VPB is the system responsible for world, civilization, relationship, emotion, and narrative pattern structures that prepare subject context before visual execution through VCA.

### PGS

Status: Register / not Freeze.

PGS is the system responsible for presence governance, pattern field analysis, observer reconstruction, and the principles that explain how presence is perceived or reconstructed.

Important: PGS contains active research hypotheses. Pattern Field, Observer Reconstruction, Presence Distribution, and Internal / External Pattern Fields are not Freeze or Canon.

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

## Register-Level Operational Layers

### Runtime

Runtime = current task / state / context layer.

Status: Register / not Freeze.

Registered entries:

- RT-CS-01｜Commercial Safety Runtime
- RT-DR-01｜Drift-resistant Runtime
- RT-CF-01｜Cinematic Focus Runtime

### Anchor / Lock

Anchor = what must remain stable and protected from drift.

Status: Register / not Freeze.

Registered entries:

- ANCHOR-CHAR-01｜Character DNA Anchor
- ANCHOR-APP-01｜Appearance Anchor
- ANCHOR-STYLE-01｜Style Package Anchor

Note: In earlier VCA conversation language, these stability mechanisms were often called Lock. GitHub uses Anchor as the neutral file name while retaining Lock as an internal conceptual alias.

## Working Cross-System Boundary

Status: Register / not Freeze.

```text
PGS
↓
VPB
↓
VCA
↓
Artwork / Generation
```

Boundary rule:

- PGS should not directly produce visual style, VCL commands, or artwork.
- VPB should not claim validated presence theory or observer reconstruction mechanics.
- VCA should not absorb VPB or PGS into visual execution layers.
- N Layer is not reclassified by the current VPB / PGS boundary audit.

## Governance Summary

### Status Flow

```text
Candidate → Audit → Register → Freeze → Canon → Archive
```

### No Silent Mutation

Frozen names, definitions, boundaries, mappings, status, and governance rules must not be changed silently. Any change requires a versioned candidate and audit trail.

### Expansion Rule

Atlas / Alice may propose new VCL codes or VCAVS packages when recurring visual patterns, tested combinations, project needs, or registry gaps appear. Proposal does not mean automatic registration.

### Research Hypothesis Rule

Research hypotheses must not silently promote themselves into Freeze or Canon. Promotion requires Test / Evidence → Audit → Register / Freeze / Canon decision.

## Current Completeness

### Strong / Operational

- VCA system definition baseline
- VCAVS / VCL terminology separation
- VCL category and numbered code baseline
- VCAVS package baseline
- VCL / VCAVS expansion governance
- GitHub-first repository policy
- RFC and audit templates
- VPB and PGS Register-level definitions
- PGS research hypothesis separation
- VPB / PGS boundary audit
- Runtime registry
- Anchor / Lock registry

### Partial / Needs Expansion

- Character registry
- Archive policy
- Google Sheets synchronization rows
- N Layer audit / placement remains paused

## Next Recommended Work

1. Create `governance/archive-policy.md`.
2. Create Character Registry RFC before any character records.
3. Sync GitHub records to Google Sheets using batch update only.
4. Continue adding registry records only through Candidate → Audit → Register → Freeze.
