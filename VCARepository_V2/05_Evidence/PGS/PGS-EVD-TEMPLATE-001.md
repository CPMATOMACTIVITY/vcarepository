---
ID: PGS-EVD-TEMPLATE-001
Title: PGS Evidence Metadata Template
Owner: PGS
Stage: Evidence
Type: TEMPLATE
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - PGS-REG-001
  - PGS-VAL-000
  - PGS-PFCV-001
SourcePath:
  - VCARepository_V2/03_Validation/PGS/PGS-VAL-000.md
  - VCARepository_V2/03_Validation/PGS/PGS-PFCV-001.md
Notes: Evidence metadata template for PGS evidence indexing. This is a template, not evidence.
---

# PGS-EVD-TEMPLATE-001｜PGS Evidence Metadata Template

## Purpose

Define the required metadata for PGS evidence records.

Evidence must not be stored as loose notes, isolated images, or unlinked outputs.

## Required Metadata

```yaml
ID:
Title:
Owner: PGS
Stage: Evidence
Type:
Status:
Version:
Created:
LastUpdated:
SourceConversation:
SourceFile:
LinkedRegistry:
LinkedResearch:
LinkedValidation:
LinkedBenchmark:
ObserverContext:
EvidenceType:
Summary:
UncertaintyNotes:
Limitations:
NextValidation:
```

## Evidence Type Examples

- worksheet output
- observer response
- visual proof
- comparison sheet
- failure log
- test run summary
- screenshot reference
- conversation-derived evidence summary

## Governance Rule

Every PGS evidence record must link to at least one validation or research record.

Evidence must not claim Canon status by itself.
