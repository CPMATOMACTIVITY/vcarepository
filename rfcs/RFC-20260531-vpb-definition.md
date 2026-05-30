# RFC｜VPB Definition

RFC ID: RFC-20260531-001
Status: Candidate
Date: 2026-05-31
Target System: VPB
Proposal Type: Definition Candidate
Reviewer: Gavin / Alice

## Title

VPB Definition and Boundary Candidate

## Summary

This RFC proposes that VPB should be formally audited and defined before creating a frozen system definition file.

VPB has been used across VCA research as the world / civilization / relationship / emotion / narrative pattern layer, but its exact definition and boundary should not be frozen without audit because the architecture has changed over time.

## Reason / Problem

The current repository has a stable VCA definition and a strong VCAVS / VCL registry foundation, but VPB has not yet been written into GitHub as a system definition.

Writing `systems/vpb-definition.md` directly would risk definition drift or premature freeze.

## Existing Records Affected

Potential future records:

```text
systems/vpb-definition.md
systems/vca-definition.md
systems/pgs-definition.md
```

## Proposed Candidate Direction

VPB may be defined as the system responsible for world, civilization, relationship, emotion, and narrative pattern structures that prepare subject context before visual execution through VCA.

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

VPB is not:

- VCAVS
- VCL
- Runtime execution
- pure visual styling
- pure image generation
- pure presence theory

VPB may be responsible for:

- world pattern
- civilization pattern
- faction / culture structure
- relationship structure
- emotional context
- narrative environment
- subject context before visual translation

## Risk

- VPB may overlap with PGS if presence / pattern reconstruction terms are not separated.
- VPB may overlap with VCA if visual execution is included too early.
- Historical definitions may differ from current PGS → VPB → VCA flow.

## Evidence / Use Case

This RFC is based on the current repository audit finding that VPB should not be written directly without a definition audit.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm current VPB purpose
- [ ] Compare with historical VPB usage
- [ ] Define boundary versus PGS
- [ ] Define boundary versus VCA
- [ ] Decide if VPB definition can enter Register or Freeze
- [ ] Avoid silent mutation of existing VCA records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
