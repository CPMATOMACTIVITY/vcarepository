# RFC｜Runtime Registry

RFC ID: RFC-20260531-003
Status: Candidate
Date: 2026-05-31
Target System: Runtime
Proposal Type: Registry Candidate
Reviewer: Gavin / Alice

## Title

Runtime Registry Candidate

## Summary

This RFC proposes creating a Runtime Registry for VCA-related runtime layers. Runtime must be separated from VCAVS and VCL.

VCAVS = predefined VCL package.
VCL = concrete visual command layer.
Runtime = current task / state / execution context layer.

## Reason / Problem

Runtime concepts have appeared repeatedly in VCA research, but without a registry they risk being mixed into VCAVS or VCL. This can cause package drift, command drift, and unclear execution control.

## Existing Records Affected

Potential future records:

```text
registry/runtime-registry.md
systems/vca-definition.md
governance/vcl-vcavs-governance.md
```

## Proposed Candidate Direction

Runtime should be registered as the layer that controls the current generation task, behavior, state, context, or operational mode.

Runtime should not be treated as:

- VCAVS package
- VCL code
- Character DNA
- Presence theory
- Worldbuilding definition

## Candidate Runtime Families

Potential initial runtime entries may include:

- Commercial Safety Runtime
- Drift-resistant Runtime
- Cinematic Focus Runtime
- Research Runtime
- Companion Runtime
- Character Lock Runtime

These should not be frozen without further audit.

## Boundary Candidate

Runtime answers:

```text
What is this generation / system execution doing right now?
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

- Runtime may overlap with VCL if visual effects are stored as runtime.
- Runtime may overlap with VPB if narrative state is confused with world structure.
- Runtime may overlap with PGS if presence principles are treated as execution state.

## Compatibility

Compatible extension. Does not modify existing frozen VCA / VCAVS / VCL records.

## Audit Checklist

- [ ] Confirm Runtime definition
- [ ] Define boundary versus VCAVS
- [ ] Define boundary versus VCL
- [ ] Define boundary versus VPB / PGS
- [ ] Decide which runtime entries can enter Register
- [ ] Avoid silent mutation of existing VCA records

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
