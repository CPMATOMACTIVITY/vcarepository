# Anchor Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Anchor / Lock
Source RFC: `rfcs/RFC-20260531-anchor-registry.md`
Source Audit: `audits/2026-05-31-anchor-registry-audit.md`

## Naming Note

In earlier VCA conversation language, these stability mechanisms were often called Lock. For repository clarity and neutral wording, this registry uses Anchor as the main file name while retaining Lock as an internal conceptual alias.

## Definition

Anchor records preserve stable references, constraints, or identity references across generation, review, or iteration.

Anchor answers:

```text
What must remain stable and protected from drift?
```

## Boundary

Anchor is not:

- VCAVS package
- VCL code
- Runtime task state
- VPB world structure
- PGS presence theory

Anchor may cover:

- character identity reference
- appearance reference
- style-package reference
- state reference
- output review reference

## Relationship

```text
Anchor = what must remain stable
Runtime = what the system is doing right now
VCAVS = which VCL package is accessed
VCL = which concrete visual commands are executed
```

## ANCHOR-CHAR-01｜Character DNA Anchor

Status: Register / not Freeze

Definition:

Character DNA Anchor preserves core character identity reference across visual production and review.

Function:

- preserve character identity
- reduce identity drift
- support recognition continuity
- separate who the subject is from how the subject is styled

Boundary:

This anchor does not define visual style package, VCL mapping, runtime state, or world context.

Risk:

May become too rigid if identity reference is treated as a single fixed image rather than a stable pattern set.

## ANCHOR-APP-01｜Appearance Anchor

Status: Register / not Freeze

Definition:

Appearance Anchor preserves the stable external appearance pattern of a subject, such as key outfit, silhouette, props, or environmental appearance markers.

Function:

- preserve appearance continuity
- reduce visual drift between iterations
- support recognizable subject presentation

Boundary:

This anchor does not define character identity by itself. It supports appearance continuity but does not replace Character DNA Anchor.

Risk:

May overfit to one outfit or setting if not separated from character identity.

## ANCHOR-STYLE-01｜Style Package Anchor

Status: Register / not Freeze

Definition:

Style Package Anchor preserves the selected VCAVS package or VCL mapping reference during a project or iteration series.

Function:

- prevent silent style package drift
- keep VCAVS mapping stable
- support reproducible visual direction

Boundary:

This anchor does not replace VCAVS. It only preserves the selected VCAVS / VCL mapping reference.

Risk:

May suppress useful visual variation if applied too rigidly.

## Candidate / Not Registered Yet

The following anchor concepts require separate audit before registration:

- Runtime State Anchor
- Output Review Anchor

## Governance Notes

Anchor entries must not be silently converted into VCAVS packages, VCL codes, or Runtime entries.

Any new anchor must enter RFC or Candidate first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```
