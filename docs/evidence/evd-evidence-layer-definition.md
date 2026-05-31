# EVD-01｜Evidence Layer Definition & Boundary v0.1

Status: Candidate
Type: Evidence Layer Foundation
Layer: Evidence Layer

## Definition

EVD｜Evidence Layer is the evidence governance layer of the VCA Repository.

It preserves and organizes the proof materials used to support validation, certification, benchmarks, research findings, and system decisions.

Evidence Layer is not the same as Atlas, IDC, or Art Module Bible.

## Core Purpose

EVD answers the question:

> What evidence supports this claim, benchmark, certification, or system decision?

## Boundary

EVD should contain:

- Benchmark evidence
- Visual proof records
- Validation evidence
- Test case evidence
- Before / after comparisons
- Reproduction notes
- Observation logs
- Certification support materials

EVD should not contain:

- A-Z production modules
- Prompt recipes
- Namespace governance rules
- Full Atlas object architecture
- IDC scoring formulas as primary definitions
- General UI or product design notes

## Relationship to IDC

IDC validates identity.

EVD stores the evidence supporting IDC validation.

IDC may cite EVD records, but IDC should not become the evidence archive itself.

```text
IDC Certification
└─ cites
   └─ EVD Evidence Record
```

## Relationship to ATL

ATL stores and retrieves knowledge objects.

EVD provides evidence objects or evidence-linked records that may be registered as Atlas Objects.

Atlas preserves and retrieves; Evidence supports claims.

```text
EVD Evidence Record
→ may become / support
ATL Atlas Object
```

## Relationship to RBL

RBL｜Reference Benchmark Layer belongs under or beside the Evidence Layer.

RBL handles benchmark references.

EVD handles the broader evidence governance structure.

```text
EVD Evidence Layer
└─ RBL Reference Benchmark Layer
```

## Evidence Object Types

| Code | Type | Meaning |
|---|---|---|
| EVD-BM | Benchmark Evidence | Reference benchmark image or case |
| EVD-VP | Visual Proof | Visual comparison or proof image |
| EVD-TC | Test Case | Controlled test evidence |
| EVD-LOG | Observation Log | Research observation record |
| EVD-CMP | Comparison Evidence | Before / after or variant comparison |
| EVD-VAL | Validation Evidence | Evidence supporting IDC / system validation |

## Evidence Quality Levels

| Level | Meaning |
|---|---|
| Raw | Unprocessed evidence |
| Candidate | Potentially useful evidence |
| Validated | Evidence checked and usable |
| Frozen | Stable reference evidence |
| Deprecated | Superseded or invalid evidence |

## Evidence Boundary Rule

A record belongs in EVD when its primary function is to support a claim, verify a result, preserve a benchmark, or document a test.

A record does not belong in EVD if its primary function is to define a system, govern a namespace, or instruct image production.

## Repository Position

```text
VCA Repository
└─ Evidence Layer
   ├─ EVD｜Evidence Layer
   └─ RBL｜Reference Benchmark Layer
```

## Verdict

EVD is accepted as the Evidence Layer foundation for VCA Repository v0.1.

This completes the initial five-layer repository architecture:

```text
Production
Governance
Certification
Knowledge
Evidence
```
