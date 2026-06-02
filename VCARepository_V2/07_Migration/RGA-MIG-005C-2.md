---
ID: RGA-MIG-005C-2
Title: VPOS System Routing Map
Owner: Governance
Stage: Migration
Type: MAP
Status: Candidate
Version: 0.1
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005C
  - RGA-MIG-005C-1
  - VPB-REG-001
  - VPOS-REG-001
  - VPB-VPOS-REL-001
  - PGS-REG-001
  - VCAVS-REG-001
  - VCL-REG-001
  - CHAR-REG-001
  - SRA-REG-001
  - GOV-TRUTH-001
  - GOV-SCORE-001
  - GOV-CANON-001
  - GOV-CLIENT-001
Notes: Candidate routing map for VPOS. Defines how VPOS routes VPB perception intent to VCARepository systems. Not Freeze or Canon.
---

# RGA-MIG-005C-2｜VPOS System Routing Map

## Status

Candidate

## Purpose

This document defines the first candidate routing map for VPOS.

VPOS is responsible for translating VPB perception intent into operational workflow and selecting which VCARepository systems should be involved.

This file is Candidate only. It does not Freeze VPOS routing behavior.

---

## 1. Routing Principle

VPOS should route based on need, not habit.

Core rule:

```text
Route only to systems required by the production goal.
```

Over-routing creates:

```text
system leakage
unnecessary complexity
style pollution
evidence confusion
client-safe risk
```

---

## 2. Primary Routing Chain

Current relationship chain:

```text
PGS = Why Presence happens
VPB = What the observer should perceive
VPOS = How the visual world is operated
VCA = How the visual result is controlled
```

Operational chain:

```text
VPB Intent
↓
VPOS Routing
↓
Selected Systems
↓
Output / Evidence / Benchmark / Client Package
```

---

## 3. System Routing Map v0.1

### VCA

Use when the task requires:

```text
visual control
art direction logic
production-level visual decision
focus / hierarchy / anti-pollution control
overall image governance
```

Do not use VCA as a vague synonym for every visual task.

---

### VCAVS

Use when the task requires:

```text
reusable visual style package
predefined VCL mapping
fast access visual style preset
reproducible style deployment
```

Do not use VCAVS as:

```text
prompt bank
character identity
worldbuilding
runtime logic
Presence system
```

---

### VCL

Use when the task requires:

```text
concrete visual command codes
category / numbered code execution
specific style-control components
reproducible visual mapping
```

Do not route to VCL if only high-level perception intent is being defined.

---

### SRA

Use when the task requires:

```text
shape recovery
shape hierarchy protection
anti shape pollution
shape vs texture control
visual readability recovery
```

Do not use SRA for:

```text
generic cleanup
render improvement
hair-only correction
style package definition
```

---

### Character Registry

Use when the task requires:

```text
identity continuity
Facial DNA Anchor
character DNA
same-person recognition
appearance / scene stress test
archetype compatibility
```

Do not use Character Registry as:

```text
style guide only
single image reference
prompt bank
costume sheet only
```

---

### PGS

Use when the task requires:

```text
Presence / Pattern research reference
Pattern Field analysis
Observer Reconstruction hypothesis
validation design
observer-response protocol
```

Do not route to PGS for normal production unless presence-related research, validation, or perception structure is relevant.

PGS must not be used to claim validated Presence without evidence.

---

### Benchmark

Use when the task requires:

```text
repeatable test case
comparison case
scenario definition
failure mode definition
controlled benchmark target
```

Do not put actual output evidence inside Benchmark records.

---

### Validation

Use when the task requires:

```text
test method
protocol
scoring boundary
counterexample test
observer protocol
controlled comparison method
```

Validation is method, not result.

---

### Evidence

Use when the task requires:

```text
actual output record
visual proof
worksheet result
observer response
comparison result
failure log
repository asset reference
```

Evidence must link to Registry / Research / Validation / Benchmark / Report.

Evidence is not Canon by itself.

---

### Archive

Use when the task requires:

```text
historical preservation
deprecated record handling
superseded record handling
rejected candidate preservation
legacy redirect
```

Archive does not mean deletion.

---

## 4. Routing Decision Table

| VPB / Production Need | Route To | Do Not Route To |
|---|---|---|
| Perception intent only | VPB | VCL / Evidence |
| Visual execution planning | VPOS + VCA | PGS as validation claim |
| Reusable style package | VCAVS + VCL | Character Registry |
| Specific visual command mapping | VCL | VPB |
| Shape readability failure | SRA | VCAVS as cleanup |
| Character identity continuity | Character Registry | VCAVS / VCL only |
| Presence research question | PGS + Validation | Evidence without data |
| Repeatable visual test case | Benchmark + Validation | Registry |
| Actual generated output proof | Evidence | Benchmark file body |
| Client-safe presentation | VPOS + GOV-CLIENT | PGS internals by default |
| Historical / superseded meaning | Archive + Legacy Mapping | Active Registry |

---

## 5. Routing Risk Controls

### Risk 1｜PGS Overuse

VPOS should not route to PGS for every emotionally meaningful output.

PGS should be used when the task explicitly involves presence research, pattern field analysis, observer reconstruction, or validation.

### Risk 2｜VCAVS / VCL Confusion

VCAVS packages call VCL codes.

VCL is execution command content.

Do not treat VCAVS as the visual language itself or VCL as a full style system.

### Risk 3｜Character Identity Collapse

If identity continuity matters, route to Character Registry.

Do not rely on style packages alone to preserve identity.

### Risk 4｜Benchmark / Evidence Collapse

Benchmark defines the case.

Evidence records the actual output or observed result.

Do not mix them.

### Risk 5｜Client-Safe Leakage

Client-facing packages should not expose full PGS / VCA / validation internals unless explicitly intended.

---

## 6. Minimal Routing Template

```yaml
VPOS_Route_ID:
Input_VPB:
Production_Need:
Primary_System:
Supporting_Systems:
Excluded_Systems:
Routing_Reason:
Governance_Risks:
Output_Destination:
Review_Needed:
```

---

## 7. Example Routes

### Example 1｜Character Production Image

```yaml
Primary_System: Character Registry
Supporting_Systems:
  - VCAVS
  - VCL
  - SRA
  - VCA
Excluded_Systems:
  - PGS unless presence research is being tested
Output_Destination: client-safe visual output or evidence depending on use
```

### Example 2｜PGS Observer Test Material

```yaml
Primary_System: PGS
Supporting_Systems:
  - Evidence
  - Validation
Excluded_Systems:
  - VCAVS unless style package is being tested
Output_Destination: 05_Evidence/PGS
```

### Example 3｜SRA Benchmark Run

```yaml
Primary_System: SRA
Supporting_Systems:
  - Benchmark
  - Validation
  - Evidence
Excluded_Systems:
  - Character Registry unless identity continuity is relevant
Output_Destination: 04_Benchmark/SRA and 05_Evidence/SRA as separate records
```

### Example 4｜Client-Safe Presentation

```yaml
Primary_System: VPOS
Supporting_Systems:
  - GOV-CLIENT
  - VCA
  - VCAVS if visual package is needed
Excluded_Systems:
  - internal PGS details
  - unfinished validation protocols
Output_Destination: client-safe package / report
```

---

## 8. Open Questions

```text
1. Should routing maps become reusable VPOS-ROUTE records under 01_Registry/VPOS?
2. Should production-specific routes live in 02_Research/VPOS until tested?
3. Should client-safe routing have a separate package standard?
4. Should routing be represented as checklist, table, or executable protocol?
5. Should routing decisions be logged in future production runs?
```

Current recommendation:

```text
Keep this routing map as Candidate until at least one VPOS production run is tested.
```

---

## 9. Recommended Next Step

```text
RGA-MIG-005C-3｜VPOS Client-Safe Package Standard
```

Purpose:

```text
Define how VPOS separates external-safe material from internal research / governance / validation logic.
```

---

## 10. Final Decision

```text
RGA-MIG-005C-2｜VPOS System Routing Map
Result: PASS AS CANDIDATE
Status: Candidate
```

VPOS System Routing Map v0.1 is ready for client-safe package standard design.

Do not Freeze yet.
