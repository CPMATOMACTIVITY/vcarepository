# RFC｜Paper Doll Runtime

RFC ID: RFC-20260531-013
Status: Candidate
Date: 2026-05-31
Target System: VCA Runtime
Proposal Type: Runtime Candidate
Reviewer: Gavin / Alice

## Title

Paper Doll Runtime Candidate

## Summary

This RFC proposes Paper Doll Runtime as a VCA Runtime entry.

Paper Doll Runtime supports character asset construction where outfit, body, overlay, and replaceable parts need clear separation and reusable structure.

## Proposed Registry ID

```text
RT-PD-01｜Paper Doll Runtime
```

## Definition Candidate

Paper Doll Runtime is a task/context layer for generating and reviewing modular character assets with clear separations between body base, outfit pieces, overlays, and replaceable components.

## Function

Paper Doll Runtime may support:

- modular outfit construction
- front-facing asset consistency
- separation of body, clothing, and overlay layers
- reusable character asset logic
- review of part boundaries and visual compatibility

## Boundary

Paper Doll Runtime is not:

- a VCAVS package
- a VCL code
- a character identity anchor
- a fixed outfit design
- a final sprite sheet specification

## Risk

- May over-constrain character pose.
- May reduce cinematic expression if used outside asset-sheet contexts.
- May mix with Character DNA if not separated carefully.

## Related Records

- Runtime Registry
- Anchor Registry
- Character Registry
- Detail Hierarchy Truth Framework

## Audit Checklist

- [ ] Confirm runtime definition
- [ ] Confirm boundary versus Character Registry and Anchor Registry
- [ ] Confirm use case for modular character assets
- [ ] Decide Register / Freeze Candidate / Reject

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
