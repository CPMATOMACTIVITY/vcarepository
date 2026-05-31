# RFC｜Facial DNA Anchor

RFC ID: RFC-20260531-024
Status: Candidate
Date: 2026-05-31
Target System: VCA Anchor / Character Identity
Proposal Type: Anchor Candidate
Reviewer: Gavin / Alice

## Title

Facial DNA Anchor Candidate

## Summary

This RFC proposes Facial DNA Anchor as an independent VCA Anchor concept.

Facial DNA Anchor preserves the stable, recognizable facial identity pattern of a character or subject, especially during character generation, replacement workflow, character lock testing, and same-face drift prevention.

## Source Audit

```text
audits/AUDIT-ANCHOR-001-facial-dna-anchor-audit.md
```

## Proposed Registry ID

```text
ANCHOR-FACE-DNA-01｜Facial DNA Anchor
```

## Definition Candidate

Facial DNA Anchor is an anchor layer that preserves the stable, recognizable facial identity pattern of a character or subject.

It may include:

- face shape
- eye shape
- brow pattern
- nose / mouth relationship
- expression tendency
- charm pattern
- age impression
- facial asymmetry or uniqueness
- facial recognition signature

## Boundary Candidate

Facial DNA Anchor is not:

- full Character DNA Anchor
- full Appearance Anchor
- hairstyle alone
- costume
- lighting
- pose
- VCAVS style
- beauty score
- generic attractive face pattern

It should not replace Character DNA Anchor or Appearance Anchor.

## Relationship Candidate

Recommended structure:

```text
Character DNA Anchor
↓
Facial DNA Anchor
+
Appearance Anchor
↓
Character Lock / Replacement Workflow
```

Facial DNA Anchor should function as a face-specific sub-anchor or dedicated anchor for recognition continuity and same-face prevention.

## Reason / Problem

LP-04 Face Similarity Drift identified a specific failure mode where unrelated characters may converge into similar facial structures, expressions, or charm patterns.

Character DNA Anchor and Appearance Anchor are both useful, but they do not explicitly isolate face identity as a review target.

## Related Records

- `ANCHOR-CHAR-01｜Character DNA Anchor`
- `ANCHOR-APP-01｜Appearance Anchor`
- `RESEARCH-CHAR-00001｜Character Lock Research`
- `RESEARCH-00003｜Latent Pollution Research`
- `RESEARCH-00004｜Replacement Workflow Research`
- `RUN-20260531-LP04-001｜Face Similarity Drift Historical Baseline`
- `RUN-20260531-LP04-002｜Controlled Face Diversity Test Design`

## Risk

### Anchor Explosion

If every visual sub-feature becomes an anchor, the registry may become too fragmented.

### Over-constrained Face

Too rigid a Facial DNA Anchor may reduce healthy expression variation.

### Beauty Standard Confusion

Facial DNA Anchor must preserve identity, not enforce generic beauty or attractiveness.

## Audit Checklist

- [ ] Confirm definition
- [ ] Confirm boundary against Character DNA Anchor / Appearance Anchor overlap
- [ ] Confirm relationship to LP-04 Face Similarity Drift
- [ ] Confirm use in Character Lock and Replacement Workflow
- [ ] Decide Register / Freeze Candidate / Reject
- [ ] Avoid automatic Alice Facial Anchor creation unless separately audited

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
