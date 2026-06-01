---
ID: RGA-MIG-004D
Title: Evidence Indexing Strategy
Owner: Governance
Stage: Migration
Type: STRATEGY
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-004
  - RGA-MIG-004A-4
  - RGA-MIG-004A-4P
  - RGA-MIG-004C
  - RGA-MIG-004C-R
  - GOV-REPO-VERIFY-001
  - GOV-CANON-001
  - GOV-SCORE-001
Notes: Cross-system evidence indexing strategy for VCARepository_V2. No evidence records migrated in this file.
---

# RGA-MIG-004D｜Evidence Indexing Strategy

## Status

Register

## Purpose

This document defines how evidence should be indexed in VCARepository_V2 across all systems.

The goal is to prevent `05_Evidence` from becoming an unstructured dump folder for images, screenshots, visual outputs, worksheets, observer responses, or conversation fragments.

This strategy does not migrate evidence. It defines the indexing rules before broader evidence migration begins.

---

## 1. Evidence Identity

Evidence is an indexed record of observed, generated, tested, compared, captured, or externally collected material that supports or challenges a Registry, Research, Validation, or Benchmark record.

Evidence is not:

```text
Registry definition
Benchmark case definition
Validation protocol
Raw image dump
Conversation log dump
Unverified proof claim
Canon claim by itself
```

---

## 2. V2 Evidence Placement Rule

Evidence records belong in:

```text
VCARepository_V2/05_Evidence/{Owner}/
```

Examples:

```text
05_Evidence/PGS/PGS-EVD-001.md
05_Evidence/SRA/SRA-EVD-001.md
05_Evidence/XF/XF-EVD-001.md
05_Evidence/VCAVS/VCAVS-EVD-001.md
```

Owner namespace follows the system primarily supported or challenged by the evidence.

---

## 3. Evidence Must Be Linked

Every evidence record must link to at least one of the following:

```text
LinkedRegistry
LinkedResearch
LinkedValidation
LinkedBenchmark
LinkedReport
```

Evidence without links is not valid V2 evidence.

If the correct link is unknown, the record should remain in Research or Migration notes until placement is determined.

---

## 4. Required Evidence Metadata

All evidence records should include:

```yaml
ID:
Title:
Owner:
Stage: Evidence
Type:
Status:
Version:
Created:
LastUpdated:
SourceConversation:
SourceFile:
SourcePath:
LinkedRegistry:
LinkedResearch:
LinkedValidation:
LinkedBenchmark:
LinkedReport:
EvidenceType:
Summary:
UncertaintyNotes:
Limitations:
NextValidation:
Notes:
```

Optional fields:

```yaml
ImageRef:
OutputRef:
ObserverContext:
PromptRef:
RunID:
SeedOrLatent:
ComparisonSet:
FailureMode:
ArchiveDecision:
```

---

## 5. Evidence Types

Recognized evidence types include:

```text
WorksheetOutput
ObserverResponse
VisualProof
ComparisonSheet
FailureLog
TestRunSummary
ScreenshotReference
ConversationDerivedSummary
GeneratedImageReference
BenchmarkRunOutput
ExternalReviewNote
```

New evidence types may be added through governance review if required.

---

## 6. Evidence vs Benchmark vs Validation

### Evidence

```text
05_Evidence
```

Stores actual outputs, observations, responses, worksheets, failure logs, comparison results, and indexed visual proof.

### Benchmark

```text
04_Benchmark
```

Defines repeatable benchmark cases, scenarios, control variables, expected observations, and failure modes.

### Validation

```text
03_Validation
```

Defines methods, protocols, test families, scoring boundaries, and validation rules.

### Registry

```text
01_Registry
```

Defines system identity, boundary, and official registry containers.

---

## 7. Image / Visual Output Rule

Images and visual outputs must not be dumped directly into evidence folders without metadata.

A visual output evidence record must state:

```text
What was generated or observed?
Which system does it test?
Which benchmark or validation does it relate to?
What does it support or challenge?
What are the limitations?
What should be tested next?
```

Raw image files, if stored later, should be referenced by ID or path from a metadata record.

---

## 8. Conversation-Derived Evidence Rule

Conversation-derived evidence must be summarized into an evidence record rather than copied as a raw chat log.

The record should include:

```text
SourceConversation
Observed finding
Linked system
Uncertainty notes
Whether image/file evidence exists
Whether the finding has been independently validated
```

Conversation-derived evidence alone cannot establish Canon.

---

## 9. Score Boundary

Evidence may include scores only when the scoring method is defined.

Allowed:

```text
provisional observation note
subjective estimate, clearly labeled
unvalidated impression, clearly labeled
score produced by a defined protocol
```

Not allowed:

```text
fake score
unexplained numerical rating
Canon-level measurement claim without protocol
Presence score without validated method
```

This follows:

```text
GOV-SCORE-001
PGS-SCORE-001
```

---

## 10. Failure Evidence Rule

Failure evidence should be preserved.

Failure records should include:

```text
Expected result
Actual result
Failed assumption
Possible responsible field / factor
Model impact
Next test required
```

Failure is evidence, not embarrassment.

This follows:

```text
GOV-ERROR-001
PGS-FAIL-001
```

---

## 11. Evidence Promotion Boundary

Evidence may support:

```text
Research refinement
Benchmark review
Validation review
Register update
Freeze candidate review
Failure analysis
```

Evidence may not directly create:

```text
Canon
validated scoring method
psychological claim
universal system rule
```

Promotion requires audit and governance review.

---

## 12. Recommended First Cross-System Pilots

After this strategy, recommended evidence pilots are:

```text
RGA-MIG-004D-1｜SRA Visual Evidence Pilot
RGA-MIG-004D-2｜XF / HSD Comparison Evidence Pilot
RGA-MIG-004D-3｜VCAVS Package Evidence Pilot
RGA-MIG-004D-4｜Character Registry Identity Continuity Evidence Pilot
```

PGS already has first evidence pilot:

```text
PGS-EVD-001-standalone-pattern-field-quantification-worksheet.md
```

---

## 13. Final Decision

```text
RGA-MIG-004D｜Evidence Indexing Strategy
Result: PASS
Status: Register
```

Evidence indexing architecture is ready for controlled pilot migration.

Recommended next item:

```text
RGA-MIG-004D-1｜SRA Visual Evidence Pilot
```

or, if archive governance should come first:

```text
RGA-MIG-004E｜Archive Policy Refinement
```
