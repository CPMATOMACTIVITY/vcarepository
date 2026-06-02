---
ID: RGA-MIG-005C-1
Title: VPOS Workflow Definition
Owner: Governance
Stage: Migration
Type: DEFINITION
Status: Candidate
Version: 0.1
Created: 2026-06-02
LastUpdated: 2026-06-02
Related:
  - RGA-MIG-005C
  - VPB-REG-001
  - VPOS-REG-001
  - VPB-VPOS-REL-001
  - PGS-REG-001
  - VCA-REG-001
  - VCAVS-REG-001
  - VCL-REG-001
  - CHAR-REG-001
  - SRA-REG-001
  - GOV-CLIENT-001
  - GOV-CANON-001
  - GOV-HUMILITY-001
Notes: First workflow definition for VPOS. Candidate only. Not Freeze or Canon.
---

# RGA-MIG-005C-1｜VPOS Workflow Definition

## Status

Candidate

## Purpose

This document defines the first working VPOS workflow model.

VPOS is currently defined as:

```text
Visual operating system for executing perception blueprints.
```

This workflow definition explains how VPOS receives VPB perception intent, translates it into production structure, routes to execution systems, checks governance, and packages outputs.

This file is Candidate only and must not be treated as Freeze or Canon.

---

## 1. Core Workflow Definition

VPOS workflow is the operational sequence that translates a perception-first blueprint into usable visual production actions.

In simple terms:

```text
VPB defines what the observer should perceive.
VPOS defines how that perception intent becomes a controlled production workflow.
```

---

## 2. VPOS Workflow v0.1

The first candidate workflow contains eight stages:

```text
1. VPB Intake
2. Production Scope Framing
3. System Routing
4. Constraint Assembly
5. Material / Output Creation
6. Governance Check
7. Packaging / Indexing
8. Review / Iteration / Archive Decision
```

---

## 3. Stage 1｜VPB Intake

### Purpose

Receive perception intent from VPB.

### Inputs

```text
Perception goal
Presence direction
Emotional direction
Observer reconstruction direction
Human value direction
World meaning direction
```

### VPOS Responsibility

VPOS translates these perception goals into production requirements.

VPOS must not overwrite VPB perception intent unless a conflict is found.

### Output

```text
VPOS-INTAKE record or intake summary
```

---

## 4. Stage 2｜Production Scope Framing

### Purpose

Define what kind of production action is needed.

### Required Questions

```text
What is being produced?
Who is it for?
Is it internal research, client-safe output, benchmark, evidence, or final production material?
What fidelity level is required?
What repeatability level is required?
What risks must be controlled?
```

### Candidate Output Types

```text
single image
character concept
visual evidence material
benchmark case
client-safe presentation package
production workflow document
style package test
identity continuity test
```

### Output

```text
VPOS-SCOPE summary
```

---

## 5. Stage 3｜System Routing

### Purpose

Choose which VCARepository systems should be involved.

### Candidate Routing Map

```text
VCA = visual control / art direction logic
VCAVS = reusable visual style package
VCL = concrete visual command language
SRA = shape recovery / shape hierarchy control
Character Registry = identity continuity
PGS = presence / pattern research reference only
Benchmark = repeatable case definition
Validation = test protocol
Evidence = indexed outputs or observations
Archive = inactive / historical / superseded material
```

### Rule

VPOS should route only to systems required by the task.

Over-routing creates unnecessary complexity and risks system leakage.

### Output

```text
VPOS-ROUTE summary
```

---

## 6. Stage 4｜Constraint Assembly

### Purpose

Convert selected systems into operational constraints.

### Constraint Types

```text
visual constraints
identity constraints
shape constraints
style package constraints
safety constraints
client-safe constraints
research / evidence constraints
archive / traceability constraints
```

### Example

For a client-safe character image package:

```text
Character Registry controls identity continuity.
VCAVS controls visual package.
SRA controls shape readability.
GOV-CLIENT controls client isolation.
Evidence layer is optional unless output is a test result.
```

### Output

```text
VPOS-CONSTRAINT summary
```

---

## 7. Stage 5｜Material / Output Creation

### Purpose

Create or prepare the required output.

### Possible Outputs

```text
image material
prompt / material spec
benchmark case
visual evidence pair
client-safe presentation summary
production checklist
workflow document
```

### Rule

Creation does not automatically equal evidence.

Evidence requires metadata and linkage.

### Output

```text
generated / created / prepared material reference
```

---

## 8. Stage 6｜Governance Check

### Purpose

Check whether the output is safe, correctly placed, and not overclaimed.

### Checklist

```text
Does the output match VPB intent?
Does it violate client boundary?
Does it expose internal research logic unnecessarily?
Does it claim validation without evidence?
Does it invent scores?
Does it belong in Registry, Research, Validation, Benchmark, Evidence, Report, Migration, or Archive?
Does it need human review before delivery?
```

### Related Governance

```text
GOV-TRUTH-001
GOV-SCORE-001
GOV-CANON-001
GOV-CLIENT-001
GOV-HUMILITY-001
GOV-ERROR-001
```

### Output

```text
VPOS-CHECK result
```

---

## 9. Stage 7｜Packaging / Indexing

### Purpose

Package the result for the correct destination.

### Possible Destinations

```text
01_Registry = official definitions / boundaries / registry containers
02_Research = candidates / hypotheses / drafts
03_Validation = protocols / test methods
04_Benchmark = repeatable case definitions
05_Evidence = indexed outputs / observations / visual proof
06_Report = summaries / reviews / reports
07_Migration = migration plans / logs / mapping
99_Archive = historical / deprecated / superseded / rejected records
Client Package = external-safe material only
```

### Rule

Client-safe packaging must separate:

```text
external-safe output
internal research logic
sensitive governance logic
validation methods
experimental records
```

### Output

```text
packaged output / indexed record / client-safe package
```

---

## 10. Stage 8｜Review / Iteration / Archive Decision

### Purpose

Decide what happens after output or record creation.

### Options

```text
accept as draft
send to audit
register
freeze review
revise
create evidence record
create benchmark record
archive as historical / superseded / rejected
stop due to insufficient evidence
```

### Rule

If output fails, record the failure instead of hiding it.

### Output

```text
review decision / next action
```

---

## 11. Minimal VPOS Workflow Template

```yaml
VPOS_Workflow_ID:
Input_VPB:
Production_Scope:
System_Routing:
Constraints:
Output_Target:
Governance_Check:
Packaging_Destination:
Review_Decision:
Next_Action:
```

---

## 12. VPOS Workflow Boundary

VPOS workflow must not:

```text
1. Decide perception intent instead of VPB.
2. Replace VCA, VCAVS, SRA, Character Registry, or PGS.
3. Collapse all systems into one prompt.
4. Treat production convenience as truth.
5. Treat generated output as validation without evidence.
6. Expose internal research logic in client-safe outputs by default.
7. Promote Candidate records to Freeze without audit.
```

---

## 13. Example Workflow Classification

### Example A｜Research Visual Material

```text
VPB intent → VPOS scope → PGS / Evidence / visual material route → material creation → evidence metadata → review
```

### Example B｜Character Production

```text
VPB intent → VPOS scope → Character Registry + VCAVS + SRA route → output creation → identity / shape check → client-safe package
```

### Example C｜Benchmark Execution

```text
VPB or system target → VPOS scope → Benchmark + Validation route → output run → Evidence indexing → Review
```

---

## 14. Open Questions

```text
1. Should VPOS workflow records live in 01_Registry/VPOS or 02_Research/VPOS first?
2. Should VPOS have reusable workflow templates per use case?
3. Should VPOS become a runtime-like layer later, or remain a production operating architecture?
4. How much of VPOS should be exposed to collaborators / clients?
5. Should VPOS package formats become client-facing or internal-only?
```

Current recommendation:

```text
Keep VPOS workflow as Research / Candidate until tested through at least one production run.
```

---

## 15. Recommended Next Step

```text
RGA-MIG-005C-2｜VPOS System Routing Map
```

Purpose:

```text
Define routing rules between VPB intent, VPOS workflow, and VCARepository systems.
```

---

## 16. Final Decision

```text
RGA-MIG-005C-1｜VPOS Workflow Definition
Result: PASS AS CANDIDATE
Status: Candidate
```

VPOS Workflow Definition v0.1 is ready for routing-map design.

Do not Freeze yet.
