# RFC｜Long Skirt Runtime

RFC ID: RFC-20260531-014
Status: Candidate
Date: 2026-05-31
Target System: VCA Runtime
Proposal Type: Runtime Candidate
Reviewer: Gavin / Alice

## Title

Long Skirt Runtime Candidate

## Summary

This RFC proposes Long Skirt Runtime as a VCA Runtime entry.

Long Skirt Runtime supports character asset or outfit generation where long skirt geometry, volume, overlap, ground relationship, and body-leg readability require special review.

## Proposed Registry ID

```text
RT-LS-01｜Long Skirt Runtime
```

## Definition Candidate

Long Skirt Runtime is a task/context layer for generating and reviewing long skirt assets with attention to volume, silhouette, fabric fall, leg concealment, and asset-layer compatibility.

## Function

Long Skirt Runtime may support:

- long skirt silhouette control
- fabric fall and volume review
- leg / body relationship checks
- front-facing paper-doll compatibility
- separation between skirt layer and body base
- avoidance of shape collapse or unreadable lower-body structure

## Boundary

Long Skirt Runtime is not:

- a fashion style by itself
- a VCAVS package
- a VCL code
- a fixed skirt design
- a character identity anchor

## Risk

- May hide leg structure too much.
- May create unclear lower-body silhouette.
- May overfit to front-facing asset sheets if used in cinematic scenes.

## Related Records

- Paper Doll Runtime
- Runtime Registry
- Anchor Registry
- Detail Hierarchy Truth Framework

## Audit Checklist

- [ ] Confirm runtime definition
- [ ] Confirm boundary versus outfit design
- [ ] Confirm relationship to Paper Doll Runtime
- [ ] Decide Register / Freeze Candidate / Reject

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
