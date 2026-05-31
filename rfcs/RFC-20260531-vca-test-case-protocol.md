# RFC｜VCA Test Case Protocol / ICG / SCC

RFC ID: RFC-20260531-023
Status: Candidate
Date: 2026-05-31
Target System: VCA Testing / Validation
Proposal Type: Protocol Candidate
Reviewer: Gavin / Alice

## Title

VCA Test Case Protocol, Independent Comparative Generation, and Shared Composition Collapse Prevention

## Summary

This RFC proposes a formal VCA Test Case Protocol for comparing VCA and non-VCA outputs without composition leakage.

The protocol includes:

- VCA Test Case Protocol
- ICG｜Independent Comparative Generation
- SCC｜Shared Composition Collapse Prevention

## Reason / Problem

Past VCA testing showed that if VCA and non-VCA variants share the same composition, pose, scene, or downgraded prompt structure, the comparison may become invalid.

The result may only compare differential rendering rather than testing VCA-specific scene, emotion, control, and identity behavior.

## Proposed Registry IDs

```text
PROTOCOL-00001｜VCA Test Case Protocol
METHOD-00001｜Independent Comparative Generation
GUARD-00001｜Shared Composition Collapse Prevention
```

## Definition Candidate

VCA Test Case Protocol is a structured comparison workflow for testing VCA outputs against non-VCA or native outputs while preventing shared-composition contamination.

## ICG Candidate Definition

Independent Comparative Generation means that VCA and non-VCA versions must be designed and generated independently before comparison.

The workflow:

```text
VCA version generated independently
Native / non-VCA version generated independently
Outputs locked
Only static composite assembly allowed afterward
```

## SCC Candidate Definition

Shared Composition Collapse Prevention is a guard rule that prevents comparisons from sharing pose, framing, scene, emotional setup, or composition inheritance when the goal is to test VCA-level differences.

## Boundary Candidate

This protocol is not:

- a style prompt
- a VCAVS package
- a VCL code
- a runtime by itself
- a single A/B image layout rule

It is a testing governance method.

## Failure Conditions

A VCA comparison may be invalid if:

- VCA and native outputs share the same base composition
- one side is only a downgraded version of the other
- only rendering style differs
- scene/emotion/control are inherited rather than independently generated
- static composite assembly changes the output content after locking

## Related Records

- Character Lock Research
- Latent Pollution Research
- Replacement Workflow Research
- Drift-resistant Runtime
- VCAVS / VCL Governance
- Core Production Knowledge Registry

## Risk

- May make tests slower.
- May require more outputs to compare fairly.
- May be overkill for quick visual exploration.
- Requires clear distinction between validation tests and casual previews.

## Audit Checklist

- [ ] Confirm protocol definition
- [ ] Confirm ICG definition
- [ ] Confirm SCC definition
- [ ] Confirm boundary against style / runtime / VCAVS
- [ ] Confirm use cases for validation testing
- [ ] Decide Register / Freeze Candidate / Reject

## Recommended Decision

Candidate → Audit required.

## Final Decision

Pending audit.
