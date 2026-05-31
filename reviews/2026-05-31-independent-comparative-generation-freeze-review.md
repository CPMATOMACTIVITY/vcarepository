# Freeze Review｜Independent Comparative Generation

Freeze Review ID: FR-20260531-005
Date: 2026-05-31
Target Record: METHOD-00001｜Independent Comparative Generation
Target System: VCA Validation / Testing
Current Status: Register / Freeze Candidate
Proposed Status: Freeze
Reviewer: Gavin / Alice

## Summary

Independent Comparative Generation is reviewed for Freeze because it is the core execution method that prevents VCA / non-VCA comparisons from becoming shared-composition differential renders.

## Freeze Criteria

### 1. Definition Stability

Stable.

Independent Comparative Generation means that VCA and non-VCA versions must be designed and generated independently before comparison.

### 2. Boundary Stability

Stable.

ICG is not a side-by-side layout rule, prompt modifier, VCAVS package, VCL code, or runtime. It is a comparative generation method.

### 3. Evidence Strength

Strong.

Prior VCA testing showed that comparisons become invalid when one side inherits the other's composition, pose, scene, or emotional setup.

### 4. Reproducibility

Reproducible.

The workflow can be repeated:

```text
VCA version generated independently
Native / non-VCA version generated independently
Outputs locked
Only static composite assembly allowed afterward
```

### 5. Commercial / Research Value

High.

ICG preserves the validity of research conclusions and prevents leakage from making VCA look better or worse through shared scene inheritance.

### 6. Drift Risk

Low-medium.

Freezing reduces validation drift, but quick previews may use simpler comparison workflows when not making formal claims.

## Evidence Reviewed

- `rfcs/RFC-20260531-vca-test-case-protocol.md`
- `audits/2026-05-31-vca-test-case-protocol-audit.md`
- `registry/validation-protocols.md`
- Related records: VCA Test Case Protocol, SCC, Latent Pollution Research.

## Counterexamples / Cautions

ICG is required for formal validation, not for casual thumbnails, mood exploration, or rough direction previews.

## Decision

Promote to Freeze.

## Required Follow-up

- Update `registry/validation-protocols.md` status for METHOD-00001 to Freeze.
- Update `INDEX.md` frozen records.
- Keep source RFC and audit references.

## No Silent Mutation Check

- [x] Existing Register / Freeze / Canon content preserved
- [x] Source RFC and Audit retained
- [x] No unrelated files changed
- [x] Freeze decision is item-by-item, not batch-promoted
