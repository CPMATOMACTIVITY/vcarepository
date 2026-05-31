# Validation Protocols Registry

Status: Register / not Freeze
Date: 2026-05-31
System: VCA Validation / Testing

## Purpose

This registry stores VCA validation and testing protocols.

Validation protocols are not VCAVS packages, not VCL codes, not runtime entries, and not image prompts. They define how tests should be structured so conclusions are trustworthy.

## Governance

Entries must enter through:

```text
Candidate → RFC → Audit → Register → Freeze → Canon
```

## PROTOCOL-00001｜VCA Test Case Protocol

Status: Freeze
Source RFC: `rfcs/RFC-20260531-vca-test-case-protocol.md`
Source Audit: `audits/2026-05-31-vca-test-case-protocol-audit.md`
Source Freeze Review: `reviews/2026-05-31-vca-test-case-protocol-freeze-review.md`

Definition:

VCA Test Case Protocol is a structured comparison workflow for testing VCA outputs against non-VCA or native outputs while preventing shared-composition contamination.

Boundary:

This protocol is not a style prompt, VCAVS package, VCL code, runtime by itself, or a simple A/B image layout rule. It is testing governance.

## METHOD-00001｜Independent Comparative Generation

Status: Freeze
Source RFC: `rfcs/RFC-20260531-vca-test-case-protocol.md`
Source Audit: `audits/2026-05-31-vca-test-case-protocol-audit.md`
Source Freeze Review: `reviews/2026-05-31-independent-comparative-generation-freeze-review.md`

Definition:

Independent Comparative Generation means that VCA and non-VCA versions must be designed and generated independently before comparison.

Workflow:

```text
VCA version generated independently
Native / non-VCA version generated independently
Outputs locked
Only static composite assembly allowed afterward
```

## GUARD-00001｜Shared Composition Collapse Prevention

Status: Freeze
Source RFC: `rfcs/RFC-20260531-vca-test-case-protocol.md`
Source Audit: `audits/2026-05-31-vca-test-case-protocol-audit.md`
Source Freeze Review: `reviews/2026-05-31-shared-composition-collapse-prevention-freeze-review.md`

Definition:

Shared Composition Collapse Prevention is a guard rule that prevents comparisons from sharing pose, framing, scene, emotional setup, or composition inheritance when the goal is to test VCA-level differences.

Invalid Test Conditions:

- VCA and native outputs share the same base composition
- one side is only a downgraded version of the other
- only rendering style differs
- scene / emotion / control are inherited rather than independently generated
- static composite assembly changes the output content after locking

## Related Records

- Character Lock Research
- Latent Pollution Research
- Replacement Workflow Research
- Drift-resistant Runtime
- VCAVS / VCL Governance
- Core Production Knowledge Registry

## Current Follow-up

- Use these protocols for formal VCA vs Native test cases.
- Keep casual previews separate from validation tests.
- Future changes require Candidate Revision and audit.
