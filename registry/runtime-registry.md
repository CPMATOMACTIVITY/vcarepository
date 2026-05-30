# Runtime Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Runtime
Source RFC: `rfcs/RFC-20260531-runtime-registry.md`
Source Audit: `audits/2026-05-31-runtime-registry-audit.md`

## Definition

Runtime is the layer that controls the current task, state, context, or operational mode during VCA work.

Runtime answers:

```text
What is the system doing right now?
```

## Boundary

Runtime is not:

- VCAVS package
- VCL code
- Character DNA
- Presence theory
- Worldbuilding definition

Runtime may cover:

- current task context
- task mode
- state control
- review checks
- drift resistance during review
- quality-control behavior

## Relationship

```text
VCAVS = predefined VCL package / fast access package
VCL = concrete visual command layer
Runtime = current task / state / context layer
```

## RT-CS-01｜Commercial Safety Runtime

Status: Register / not Freeze

Definition:

Commercial Safety Runtime is a review layer for checking whether an output is commercially deliverable.

Function:

- check anatomy integrity
- check hand / limb integrity
- check repeating texture artifact
- check texture collapse
- check AI artifact
- check delivery risk

Boundary:

This runtime does not create visual style. It prevents delivery failure.

Risk:

May over-clean outputs and reduce cinematic energy if applied too aggressively.

## RT-DR-01｜Drift-resistant Runtime

Status: Register / not Freeze

Definition:

Drift-resistant Runtime is a review layer for reducing identity, style, archetype, or narrative drift.

Function:

- verify identity before review
- check drift after output
- prevent silent mutation of subject / style / role
- support registry-based consistency checks

Boundary:

This runtime does not define the subject, style package, or VCL mapping. It checks whether output is drifting away from registered anchors.

Risk:

May become too conservative and suppress useful variation.

## RT-CF-01｜Cinematic Focus Runtime

Status: Register / not Freeze

Definition:

Cinematic Focus Runtime is a review layer for managing focus hierarchy, detail density, and visual priority.

Function:

- control focus density
- preserve detail hierarchy
- maintain visual priority
- protect negative space
- reduce equal-density AI detail distribution

Boundary:

This runtime is not a VCL composition code. It governs review emphasis and focus behavior.

Risk:

May reduce detail too much if applied without subject or commercial needs.

## RT-PD-01｜Paper Doll Runtime

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-paper-doll-runtime.md`
Source Audit: `audits/2026-05-31-paper-doll-runtime-audit.md`

Definition:

Paper Doll Runtime is a task/context layer for generating and reviewing modular character assets with clear separations between body base, outfit pieces, overlays, and replaceable components.

Function:

- modular outfit construction
- front-facing asset consistency
- separation of body, clothing, and overlay layers
- reusable character asset logic
- review of part boundaries and visual compatibility

Boundary:

This runtime is not a VCAVS package, VCL code, character identity anchor, fixed outfit design, or final sprite sheet specification.

Risk:

May over-constrain character pose or reduce cinematic expression if used outside asset-sheet contexts.

## RT-LS-01｜Long Skirt Runtime

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-long-skirt-runtime.md`
Source Audit: `audits/2026-05-31-long-skirt-runtime-audit.md`

Definition:

Long Skirt Runtime is a task/context layer for generating and reviewing long skirt assets with attention to volume, silhouette, fabric fall, leg concealment, and asset-layer compatibility.

Function:

- long skirt silhouette control
- fabric fall and volume review
- leg / body relationship checks
- front-facing paper-doll compatibility
- separation between skirt layer and body base
- avoidance of shape collapse or unreadable lower-body structure

Boundary:

This runtime is not a fashion style, VCAVS package, VCL code, fixed skirt design, or character identity anchor.

Risk:

May hide leg structure too much or create unclear lower-body silhouette.

## RT-SH-01｜Shoe Runtime

Status: Register / not Freeze
Source RFC: `rfcs/RFC-20260531-shoe-runtime.md`
Source Audit: `audits/2026-05-31-shoe-runtime-audit.md`

Definition:

Shoe Runtime is a task/context layer for generating and reviewing shoes as character asset components, with attention to pair consistency, direction, scale, contact, and attachment to the body.

Function:

- left/right shoe consistency
- foot orientation review
- ground contact checks
- scale consistency
- compatibility with skirt / pants / body base
- avoidance of floating shoes or unclear ankle connection

Boundary:

This runtime is not a footwear style, VCAVS package, VCL code, character identity anchor, or fixed shoe design.

Risk:

May over-focus on front-view asset logic or become too rigid for dynamic poses.

## Candidate / Not Registered Yet

The following runtime concepts require separate audit before registration:

- Research Runtime
- Companion Runtime
- Character Lock Runtime

## Governance Notes

Runtime entries must not be silently converted into VCAVS packages or VCL codes.

Any new runtime must enter RFC or Candidate first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```
