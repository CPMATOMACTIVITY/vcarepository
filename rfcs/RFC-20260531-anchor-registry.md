# RFC｜Anchor Registry

RFC ID: RFC-20260531-004
Status: Candidate
Date: 2026-05-31
Target System: Anchor / Lock
Proposal Type: Registry Candidate
Reviewer: Gavin / Alice

## Title

Anchor Registry Candidate

## Summary

This RFC proposes creating an Anchor Registry for VCA-related stability mechanisms. In earlier conversation language, some of these were called lock mechanisms. This file uses the more neutral term Anchor Registry.

Anchor records preserve stable references or constraints during visual production and review.

## Reason / Problem

Anchor concepts have appeared repeatedly in VCA research, especially around Character DNA, Appearance Anchor, style-package consistency, and anti-drift review. Without a registry, anchor concepts may be mixed with Runtime, VCAVS, or VCL.

## Existing Records Affected

Potential future records:

```text
registry/anchor-registry.md
registry/runtime-registry.md
systems/vca-definition.md
governance/vcl-vcavs-governance.md
```

## Proposed Candidate Direction

Anchor records should preserve stable references, constraints, or identity references across generation, review, or iteration.

Anchor records should not be treated as:

- VCAVS package
- VCL code
- Runtime task state
- VPB world structure
- PGS presence theory

## Candidate Anchor Families

Potential initial entries may include:

- Character DNA Anchor
- Appearance Anchor
- Style Package Anchor
- Runtime State Anchor
- Output Review Anchor

These should not be frozen without further audit.

## Boundary Candidate

Anchor answers:

```text
What must remain stable and protected from drift?
```

Runtime answers:

```text
What is the system doing right now?
```

VCAVS answers:

```text
Which VCL package is being accessed?
```

VCL answers:

```text
Which concrete visual commands are being executed?
```

## Risk

- Anchor may overlap with Runtime if active review behavior is stored as anchor.
- Anchor may overlap with Character DNA if identity definition and identity preservation are not separated.
- Anchor may become too rigid and reduce useful creative variation.
- Anchor may be mistaken for final validation rather than stability preservation.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm Anchor definition
- [ ] Define boundary versus Runtime
- [ ] Define boundary versus Character DNA / Appearance Anchor
- [ ] Define boundary versus VCAVS / VCL
- [ ] Decide which anchor entries can enter Register
- [ ] Avoid silent mutation of existing VCA records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
