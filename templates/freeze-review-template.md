# Freeze Review Template

Status: TEMPLATE
System: VCA Repository

Use this template when reviewing whether a Register / Freeze Candidate item should be promoted to Freeze.

---

## Freeze Review ID

FR-YYYYMMDD-XXX

## Target Record

Registry ID, file path, or proposal title.

```text
Example:
ARTIFACT-00001｜Fish Scale Artifact
FRAMEWORK-00001｜Detail Hierarchy Truth Framework
RULE-00001｜Commercial Delivery Failure Rule
```

## Target System

- VCA
- VPB
- PGS
- VCAVS
- VCL
- Runtime
- Anchor
- Character
- Core Production Knowledge
- Governance
- Other

## Current Status

Register / Freeze Candidate

## Proposed Status

Freeze / Keep as Register / Reject Freeze / Archive / Supersede

## Summary

Briefly state what is being reviewed and why Freeze is being considered.

## Freeze Criteria

### 1. Definition Stability

- Stable / Partially stable / Unstable

Question:

```text
Is the definition clear enough to preserve and reuse without drift?
```

### 2. Boundary Stability

- Stable / Partially stable / Unstable

Question:

```text
Is the boundary clear enough to prevent misuse or overlap?
```

### 3. Evidence Strength

- Strong / Medium / Weak

Question:

```text
Is there enough repeated evidence, testing, or audit history?
```

### 4. Reproducibility

- Reproducible / Partially reproducible / Not reproducible

Question:

```text
Can the record be applied consistently across future work?
```

### 5. Commercial / Research Value

- High / Medium / Low

Question:

```text
Does this record protect meaningful VCA quality, research, or governance value?
```

### 6. Drift Risk

- Low / Medium / High

Question:

```text
Would freezing this now reduce drift, or create false certainty?
```

## Evidence Reviewed

List related RFCs, audits, registry files, visual tests, conversations, or generated outputs.

## Counterexamples / Cautions

Record any cases where this rule may fail, be over-applied, or require context.

## Decision

- Promote to Freeze
- Keep as Register / Freeze Candidate
- Return to Register
- Reject Freeze
- Supersede
- Archive

## Required Follow-up

List follow-up actions if not fully frozen, or migration/update actions if frozen.

## No Silent Mutation Check

- [ ] Existing Register / Freeze / Canon content preserved
- [ ] Version or status change recorded
- [ ] Source RFC and Audit retained
- [ ] No unrelated files changed
- [ ] Freeze decision is item-by-item, not batch-promoted

## Review Date

YYYY-MM-DD

## Reviewer

Gavin / Alice / Atlas / Other
