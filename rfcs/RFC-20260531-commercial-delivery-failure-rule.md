# RFC｜Commercial Delivery Failure Rule

RFC ID: RFC-20260531-010
Status: Candidate
Date: 2026-05-31
Target System: VCA Core Production Knowledge
Proposal Type: Production Rule Candidate
Reviewer: Gavin / Alice

## Title

Commercial Delivery Failure Rule Candidate

## Summary

This RFC proposes Commercial Delivery Failure Rule as a VCA Core Production Knowledge item.

The core rule is that if an image cannot be delivered to a client or used commercially due to visible AI defects, artifact pollution, anatomy failure, or unacceptable production risk, it must be judged as a failed output regardless of aesthetic strengths.

## Proposed Registry ID

```text
RULE-00001｜Commercial Delivery Failure Rule
```

## Definition Candidate

Commercial Delivery Failure Rule states:

```text
If an output cannot be delivered to a client, it is a failure.
```

This applies even if the image has strong composition, lighting, mood, or character appeal.

## Failure Conditions

Potential failure conditions include:

- visible AI artifact
- hand or limb failure
- anatomy inconsistency
- fish scale artifact
- texture collapse
- overpaint ghosting
- unreadable or broken client-facing detail
- subject identity drift
- commercial surface quality failure

## Boundary Candidate

This rule is not an aesthetic preference rule.

It does not mean every imperfect image fails. It applies when the defect creates delivery risk, client-facing risk, or commercial quality loss.

## Commercial Relevance

The rule protects:

- client delivery quality
- professional trust
- production reliability
- VCA commercial standard
- audit consistency

## Related Research

- Fish Scale Artifact
- Detail Hierarchy Truth Framework
- X5 Commercial Delivery Safety
- Runtime Commercial Safety
- AI Decontamination

## Risk

- May be over-applied and reject useful exploratory images.
- Needs distinction between research exploration and final delivery.
- Requires context-aware judgement for internal tests versus client outputs.

## Audit Checklist

- [ ] Confirm definition
- [ ] Confirm boundary between exploration and delivery
- [ ] Confirm commercial relevance
- [ ] Confirm relationship to Fish Scale Artifact and X5
- [ ] Decide Register / Freeze Candidate / Reject
- [ ] Avoid silent mutation of existing records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
