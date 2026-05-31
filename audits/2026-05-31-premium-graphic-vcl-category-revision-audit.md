# Premium Graphic VCL Category Revision Audit

Status: Audit Record
System: VCA Repository
Date: 2026-05-31
Reviewer: Gavin / Atlas

---

## Audit ID

AUDIT-20260531-premium-graphic-vcl-category-revision

## Target Record

```text
rfcs/RFC-20260531-premium-graphic-vcl-vcavs-candidate.md
audits/2026-05-31-premium-graphic-vcl-category-audit.md
P｜Premium Graphic
VCAVS-CANDIDATE｜Premium Graphic Hero Poster
```

## Target System

- VCL
- VCAVS

## Audit Type

- Boundary Audit
- Definition Audit
- Registry Audit
- Mapping Audit
- Risk Audit

## Current Status

Candidate / audited once / not Register / not Freeze / not Canon

## Proposed Status

Revision Candidate / requires additional validation

## Summary of Finding

This revision audit supersedes the earlier audit recommendation to register all P1–P6 codes together. After boundary review, P5｜Icon Prop Readability and P6｜Commercial Poster Readability are not considered core Premium Graphic VCL codes at this stage.

P｜Premium Graphic remains a reasonable VCL candidate category, but the core should be narrowed to the intrinsic visual-language controls that define Premium Graphic itself:

```text
P1｜Graphic Shape Hierarchy
P2｜Limited Premium Palette
P3｜Flat Premium Rendering
P4｜Graphic Surface Block
```

P5 and P6 are better treated as application-level or cross-category controls until separately audited. P5 may belong to an object / prop governance layer, while P6 may belong to composition, package boundary, or VCAVS function language rather than the Premium Graphic core.

The audit also adds three required non-mechanical validation archetypes before registration:

```text
Chinese Heroine
Fashion Character
Mascot Character
```

## Evidence Reviewed

- `registry/vcl-registry-v0.1.md`
- `registry/vcavs-package-registry-v0.1.md`
- `governance/vcl-vcavs-governance.md`
- `rfcs/RFC-20260531-premium-graphic-vcl-vcavs-candidate.md`
- `audits/2026-05-31-premium-graphic-vcl-category-audit.md`
- Conversation review: user correction that the route is Premium Graphic, not primarily Mechanical.
- Conversation review: user correction that Commercial Poster Readability and Icon Prop Readability should not be treated as P core controls.

## Checks

### Definition

Clear with revision required.

P｜Premium Graphic should define the intrinsic Premium Graphic visual language, not all output applications that can use the style.

Core definition should emphasize:

- graphic shape hierarchy
- limited premium palette
- flat premium rendering
- large readable surface blocks

It should not include every poster or prop control by default.

### Boundary

Clearer after revision.

P5 and P6 introduce boundary risk:

- P5｜Icon Prop Readability may belong to a future object / prop control category or a package-specific extension.
- P6｜Commercial Poster Readability may belong to G｜Composition, VCAVS package function, or a separate delivery / layout control.

Therefore P5 and P6 should not be registered as P core in the first Premium Graphic candidate.

### Naming

Stable with narrowed scope.

P｜Premium Graphic remains acceptable as a category name. The category should not be renamed silently.

### Reproducibility

Partially reproducible.

Holy Sword validates the basic direction. Mechanical tests provide stress-test evidence, but the category still needs non-mechanical validation before Register.

Required validation archetypes:

```text
Chinese Heroine
Fashion Character
Mascot Character
```

Each validation should confirm whether P1–P4 alone can preserve Premium Graphic behavior without relying on prop readability or poster-output controls.

### Risk

Medium.

Main risks:

1. P｜Premium Graphic becomes too broad if application controls remain inside the core.
2. P5 and P6 could create overlap with future prop, composition, or delivery categories.
3. Registering too early could freeze a style that has only one strong non-mechanical proof point.
4. Mechanical stress-test evidence may distort the Premium Graphic category if used as primary evidence.

### Compatibility

Compatible revision.

This audit does not mutate existing frozen entries. It refines the previous Candidate / Audit path and prevents premature registration.

## Decision

Do not register P｜Premium Graphic yet.

Keep P｜Premium Graphic as Revision Candidate pending three non-mechanical validations:

```text
Chinese Heroine
Fashion Character
Mascot Character
```

For the next validation cycle, treat the Premium Graphic core as:

```text
P1｜Graphic Shape Hierarchy
P2｜Limited Premium Palette
P3｜Flat Premium Rendering
P4｜Graphic Surface Block
```

Hold the following outside P core:

```text
P5｜Icon Prop Readability
P6｜Commercial Poster Readability
```

P5 and P6 may be reintroduced later only through separate audit or as VCAVS package-level function / boundary language.

## Required Follow-up

1. Run Premium Graphic validation on Chinese Heroine.
2. Run Premium Graphic validation on Fashion Character.
3. Run Premium Graphic validation on Mascot Character.
4. Re-audit whether P1–P4 are sufficient for Register / not Freeze.
5. Separately decide whether Icon Prop Readability requires a future object / prop governance category.
6. Separately decide whether Commercial Poster Readability should remain under G｜Composition, VCAVS package function, or a delivery rule.
7. Do not update `registry/vcl-registry-v0.1.md` or `registry/vcavs-package-registry-v0.1.md` until the validation cycle is complete.

## No Silent Mutation Check

- [x] Existing frozen/canon content preserved
- [x] Revision candidate created if needed
- [x] Old version retained or archived
- [x] Change reason recorded

## Audit Date

2026-05-31

## Reviewer

Gavin / Atlas
