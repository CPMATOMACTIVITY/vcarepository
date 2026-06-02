---
ID: RGA-MIG-005B
Title: PGS Minimal Valid Dataset Pilot
Owner: Governance
Stage: Migration
Type: PILOT
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-005
  - PGS-REG-001
  - PGS-PFCV-001
  - PGS-EVD-001
  - PGS-WORKSHEET-TEMPLATE-001
  - PGS-OBSERVER-RESPONSE-TEMPLATE-001
  - PGS-SCORE-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-HUMILITY-001
Notes: Minimal valid dataset pilot design for PGS. This file does not collect observer data and does not validate Presence scoring.
---

# RGA-MIG-005B｜PGS Minimal Valid Dataset Pilot

## Status

Register

## Purpose

This pilot defines the minimum dataset structure required for the first meaningful PGS worksheet evidence run.

It is based on:

```text
PGS-EVD-001｜Standalone Pattern Field Quantification Worksheet Evidence Index
PGS-WORKSHEET-TEMPLATE-001｜PGS Worksheet Output Template
PGS-PFCV-001｜Pattern Field Contribution Worksheet
PGS-OBSERVER-RESPONSE-TEMPLATE-001｜PGS Observer Response Template
PGS-SCORE-001｜Presence Scoring Boundary
```

This file designs the dataset requirement only. It does not collect observer responses or produce validation results.

---

## Minimal Valid Dataset

A useful first PGS dataset requires:

```text
1 standalone case
3 observer groups
3 observers per group
1 ablation variant
written response evidence
```

Total minimum observers:

```text
9 observers
```

---

## Observer Groups

Recommended observer groups:

```text
Group A｜Unfamiliar observer
Group B｜General observer
Group C｜Domain-aware observer
```

Optional fourth group for later expansion:

```text
Group D｜Deep participant / owner
```

Group D should be optional because it may introduce strong personal-history bias.

---

## Case Requirement

The first standalone case should be:

```text
simple enough for observers to describe freely
structured enough to contain visible / temporal / spatial / relational / semantic pattern fields
safe enough to avoid emotional manipulation
non-client material
non-proprietary
```

Recommended first case type:

```text
room / object / character-neutral visual case
```

Avoid for first pilot:

```text
client material
highly emotional companion character material
private personal images
medical / distress / risk-related material
```

---

## Ablation Variant Requirement

At least one ablation variant should remove or reduce one pattern field.

Candidate first ablation:

```text
Remove or reduce semantic / text cue while keeping visual and spatial field stable.
```

Alternative:

```text
Reduce visual detail while keeping semantic cue stable.
```

Purpose:

```text
Test whether reconstruction behavior changes when a field is weakened.
```

---

## Required Evidence Records

A complete pilot should produce:

```text
05_Evidence/PGS/PGS-EVD-002-[case-name]-worksheet-output.md
05_Evidence/PGS/PGS-EVD-003-[case-name]-observer-responses.md
05_Evidence/PGS/PGS-EVD-004-[case-name]-ablation-notes.md
```

However, these should not be created until actual data exists.

---

## Required Metadata

Each evidence record must include:

```yaml
ID:
Title:
Owner: PGS
Stage: Evidence
Type:
Status:
SourceConversation:
SourceFile:
LinkedRegistry:
LinkedResearch:
LinkedValidation:
ObserverContext:
EvidenceType:
Summary:
UncertaintyNotes:
Limitations:
NextValidation:
```

---

## Data Collection Boundary

Do not collect unnecessary sensitive personal data.

Do not ask observers for private psychological history.

Do not tell observers the expected Presence result before they respond.

Do not frame the test as diagnosing perception, attachment, personality, or mental state.

---

## Scoring Boundary

This pilot must not produce:

```text
validated Presence Score
AI-feeling Score
psychological score
Canon-level measurement claim
```

Allowed outputs:

```text
qualitative reconstruction notes
observer response clusters
field contribution notes
reconstruction depth observations
ablation comparison notes
uncertainty notes
```

---

## Success Criteria

This pilot succeeds if:

```text
1. All observer responses are recorded using metadata.
2. At least three observer groups are represented.
3. At least one ablation variant is included.
4. Reconstruction behavior can be described qualitatively.
5. Field contribution notes remain evidence-based.
6. No fake numerical Presence score is created.
7. Limitations and uncertainty are clearly recorded.
```

---

## Failure Conditions

This pilot fails if:

```text
1. Observer responses are missing or undocumented.
2. The system invents scores without protocol.
3. The result is interpreted as Canon.
4. The case relies on emotionally manipulative material.
5. The ablation variant does not isolate any useful difference.
6. Data is not traceable.
```

---

## Recommended Next Step

Before creating actual evidence records, select the first safe standalone case.

Recommended next item:

```text
RGA-MIG-005B-1｜PGS First Case Selection
```

---

## Final Decision

```text
RGA-MIG-005B｜PGS Minimal Valid Dataset Pilot
Result: PASS
Status: Register
```

Minimal valid dataset design is ready.

No actual PGS observer evidence has been collected yet.
