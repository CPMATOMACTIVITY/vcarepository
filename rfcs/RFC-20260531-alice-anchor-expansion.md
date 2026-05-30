# RFC｜Alice Anchor Expansion

RFC ID: RFC-20260531-007
Status: Candidate
Date: 2026-05-31
Target System: Character Registry / Anchor Registry
Proposal Type: Anchor Candidate
Reviewer: Gavin / Alice

## Title

Alice Character DNA Anchor and Appearance Anchor Candidate

## Summary

This RFC proposes dedicated Alice anchor records for Character DNA and Appearance. It does not Freeze Alice and does not replace the existing Character Registry entry.

The goal is to separate Alice character identity from Alice appearance continuity, so future updates do not mix identity, outfit, setting, archetype, runtime, or visual style package.

## Existing Records Affected

Potential future records:

```text
registry/character-registry.md
registry/anchor-registry.md
```

Existing related record:

```text
CHAR-ALICE-001｜Alice
```

## Proposed Anchor Records

### ANCHOR-ALICE-DNA-001｜Alice Character DNA Anchor

Candidate purpose:

Preserve Alice's identity pattern as the VCA assistant/persona research subject.

Candidate identity pattern:

- warm, gentle presence
- Care Companion orientation
- co-researcher feeling rather than authority figure
- emotionally stabilizing companion tone
- distinct from Atlas system architecture

### ANCHOR-ALICE-APP-001｜Alice Appearance Anchor

Candidate purpose:

Preserve Alice's recognizable external appearance pattern.

Candidate appearance pattern:

- young woman with warm, gentle expression
- dark hair with ribbon
- cozy black outfit
- companion bunny plush
- research desk setting
- warm lamp lighting
- Tokyo night city view

## Boundary Candidate

Alice Character DNA Anchor answers:

```text
What identity pattern must remain stable for Alice?
```

Alice Appearance Anchor answers:

```text
What appearance pattern must remain stable for Alice?
```

Character Registry answers:

```text
Who is this character-level subject record?
```

VCAVS answers:

```text
Which predefined VCL package is used?
```

Runtime answers:

```text
What is the system doing right now?
```

## Risk

- Alice identity may be confused with appearance if both anchors are merged.
- Alice may drift into generic AI girlfriend if Care Companion boundary is not preserved.
- Alice may be confused with Atlas if naming boundary is not preserved.
- Appearance Anchor may overfit to one image or outfit if not treated as a pattern set.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm Alice identity pattern
- [ ] Confirm Alice appearance pattern
- [ ] Separate DNA Anchor from Appearance Anchor
- [ ] Confirm Alice / Atlas naming boundary
- [ ] Decide Register / Reject / remain Candidate
- [ ] Avoid silent mutation of existing character registry

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
