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
- facial identity reference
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

Definition: Character DNA Anchor preserves core character identity reference across visual production and review.

## ANCHOR-FACE-DNA-01｜Facial DNA Anchor

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-facial-dna-anchor.md`
Source Audit: `audits/2026-05-31-facial-dna-anchor-rfc-audit.md`
Source Concept Audit: `audits/AUDIT-ANCHOR-001-facial-dna-anchor-audit.md`

Definition: Facial DNA Anchor preserves the stable, recognizable facial identity pattern of a character or subject.

May include:

- face shape
- eye shape
- brow pattern
- nose / mouth relationship
- expression tendency
- charm pattern
- age impression
- facial asymmetry or uniqueness
- facial recognition signature

Boundary: Facial DNA Anchor is not full Character DNA Anchor, full Appearance Anchor, hairstyle alone, costume, lighting, pose, VCAVS style, beauty score, or generic attractive face pattern.

Relationship:

```text
Character DNA Anchor
↓
Facial DNA Anchor
+
Appearance Anchor
↓
Character Lock / Replacement Workflow
```

## ANCHOR-APP-01｜Appearance Anchor

Status: Register / not Freeze

Definition: Appearance Anchor preserves the stable external appearance pattern of a subject.

## ANCHOR-STYLE-01｜Style Package Anchor

Status: Register / not Freeze

Definition: Style Package Anchor preserves the selected VCAVS package or VCL mapping reference during a project or iteration series.

## ANCHOR-ALICE-DNA-001｜Alice Character DNA Anchor

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-alice-anchor-expansion.md`
Source Audit: `audits/2026-05-31-alice-anchor-expansion-audit.md`

Definition: Preserves Alice's identity pattern as the VCA assistant/persona research subject.

Pattern Summary:

- warm and gentle presence
- Care Companion orientation
- co-researcher feeling rather than authority figure
- emotionally stabilizing companion tone
- distinct from Atlas system architecture

Boundary: This anchor is for Alice identity continuity. It does not define visual style package, runtime role, or system architecture.

## ANCHOR-ALICE-APP-001｜Alice Appearance Anchor

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-alice-anchor-expansion.md`
Source Audit: `audits/2026-05-31-alice-anchor-expansion-audit.md`

Definition: Preserves Alice's recognizable external appearance pattern.

Pattern Summary:

- warm, gentle expression
- dark hair with ribbon
- cozy black outfit
- companion bunny plush
- research desk setting
- warm lamp lighting
- Tokyo night city view

Boundary: This anchor supports appearance continuity but does not replace Alice Character DNA Anchor.

## Candidate / Not Registered Yet

The following anchor concepts require separate audit before registration:

- Runtime State Anchor
- Output Review Anchor
- Alice Facial DNA Anchor, if future visual evidence requires a dedicated Alice face-specific anchor

## Governance Notes

Anchor entries must not be silently converted into VCAVS packages, VCL codes, or Runtime entries.

Any new anchor must enter RFC or Candidate first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```
