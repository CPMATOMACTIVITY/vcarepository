# RFC｜Shoe Runtime

RFC ID: RFC-20260531-015
Status: Candidate
Date: 2026-05-31
Target System: VCA Runtime
Proposal Type: Runtime Candidate
Reviewer: Gavin / Alice

## Title

Shoe Runtime Candidate

## Summary

This RFC proposes Shoe Runtime as a VCA Runtime entry.

Shoe Runtime supports character asset or outfit generation where shoes require correct orientation, pair consistency, scale, contact with ground, and compatibility with body pose and outfit layers.

## Proposed Registry ID

```text
RT-SH-01｜Shoe Runtime
```

## Definition Candidate

Shoe Runtime is a task/context layer for generating and reviewing shoes as character asset components, with attention to pair consistency, direction, scale, contact, and attachment to the body.

## Function

Shoe Runtime may support:

- left/right shoe consistency
- foot orientation review
- ground contact checks
- scale consistency
- compatibility with skirt / pants / body base
- avoidance of floating shoes or unclear ankle connection

## Boundary

Shoe Runtime is not:

- a footwear style by itself
- a VCAVS package
- a VCL code
- a character identity anchor
- a fixed shoe design

## Risk

- May over-focus on front-view asset logic.
- May become too rigid for dynamic poses.
- May overlap with anatomy checks if not scoped as asset review.

## Related Records

- Paper Doll Runtime
- Long Skirt Runtime
- Runtime Registry
- Anatomy Integrity / X2

## Audit Checklist

- [ ] Confirm runtime definition
- [ ] Confirm boundary versus footwear design
- [ ] Confirm relationship to Paper Doll / Long Skirt Runtime
- [ ] Decide Register / Freeze Candidate / Reject

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
