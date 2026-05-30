# RFC｜PGS Definition

RFC ID: RFC-20260531-002
Status: Candidate
Date: 2026-05-31
Target System: PGS
Proposal Type: Definition Candidate
Reviewer: Gavin / Alice

## Title

PGS Definition and Boundary Candidate

## Summary

This RFC proposes that PGS should be formally audited and defined before creating a frozen system definition file.

PGS has been used as the presence / pattern / reconstruction / observer-governance layer, but its exact definition and relationship with VPB and VCA should be audited before being written as a frozen repository definition.

## Reason / Problem

The current repository has a stable VCA definition and VCAVS / VCL baseline. However, PGS contains active research hypotheses including Pattern Field, Observer Reconstruction, Presence Distribution, and Internal / External Pattern Fields.

Because these concepts remain partly research-level, direct freeze would risk canonizing unstable theory.

## Existing Records Affected

Potential future records:

```text
systems/pgs-definition.md
systems/vpb-definition.md
systems/vca-definition.md
registry/research-hypothesis.md
```

## Proposed Candidate Direction

PGS may be defined as the system responsible for presence governance, pattern field analysis, observer reconstruction, and the principles that explain how presence is perceived or reconstructed.

Working relationship candidate:

```text
PGS
↓
VPB
↓
VCA
↓
Artwork / Generation
```

## Boundary Candidate

PGS is not:

- VCAVS
- VCL
- Runtime execution
- pure visual styling
- pure worldbuilding
- direct image generation

PGS may be responsible for:

- Presence governance
- Pattern Field analysis
- Observer Reconstruction hypothesis
- Internal / External Pattern Fields
- Presence Distribution
- reconstruction behavior validation

## Risk

- PGS contains hypotheses that may not be fully validated.
- Some PGS terms may overlap with VPB if world / civilization pattern structures are not separated.
- Some PGS terms may overlap with VCA if visual presence is treated as direct image styling.

## Evidence / Use Case

This RFC is based on repository audit findings and prior governance concerns that PGS should not be frozen from memory without a dedicated definition and boundary audit.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm current PGS purpose
- [ ] Separate validated governance from active hypotheses
- [ ] Define boundary versus VPB
- [ ] Define boundary versus VCA
- [ ] Decide which parts are Register, Freeze, or Research Hypothesis
- [ ] Avoid silent mutation of existing VCA records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
