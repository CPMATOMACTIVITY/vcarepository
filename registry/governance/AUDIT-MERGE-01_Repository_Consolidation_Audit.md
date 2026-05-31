# AUDIT-MERGE-01｜Repository Consolidation Audit

Status: Updated to Repository  
Date: 2026-05-31  
Decision Authority: Alice / VCA Research Governance  
Repository Area: Repository Governance / Consolidation / Cross-Linking

---

## 1. Audit Purpose

This document begins the consolidation phase after the 0531 Recovery Wave.

The Recovery Wave restored high-risk scattered research into repository recovery index files.

The next task is not more recovery, but consolidation:

```text
Merge
Deduplicate
Cross-link
Split atomic files
Build main index
Protect original recovery records
```

This audit defines how consolidation should proceed without accidentally deleting or mutating recovered research.

---

## 2. Scope

This consolidation audit covers the following recovery files:

```text
AUDIT-RECOVERY-01｜SRA Registry Recovery
AUDIT-RECOVERY-02｜Character Registry Recovery
AUDIT-RECOVERY-03｜PGS Foundation Recovery
AUDIT-RECOVERY-04｜VCAVS / VCL Governance Recovery
AUDIT-RECOVERY-05｜VPB / VPOS Recovery
AUDIT-RECOVERY-06｜PGS Validation Program Recovery
AUDIT-RECOVERY-07｜VCA Governance Recovery
```

The audit does not delete or rewrite recovery files.

---

## 3. Consolidation Rule

### MERGE-GOV-01｜Recovery Files Are Historical Records

**Decision:** Freeze

Recovery index files are historical recovery records.

They should not be deleted after consolidation.

They may be linked, summarized, or superseded by atomic registry files, but the original recovery record should remain available for traceability.

---

### MERGE-GOV-02｜No Destructive Merge

**Decision:** Freeze

No consolidation step should destructively remove content unless:

```text
1. The content is duplicated elsewhere
2. The replacement location is verified
3. The reason is documented
4. The original recovery source remains traceable
```

---

### MERGE-GOV-03｜Atomic Files Should Reference Recovery Source

**Decision:** Freeze

When creating atomic registry files from recovery indexes, each atomic file should include:

```text
Source Recovery File
Original Decision
Current Status
Date Created
Revision Notes
```

This preserves provenance.

---

## 4. Current Repository Architecture After Recovery Wave

Current recovered structure:

```text
registry/
├─ governance/
│  ├─ AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
│  └─ AUDIT-MERGE-01_Repository_Consolidation_Audit.md
│
├─ pgs/
│  ├─ AUDIT-RECOVERY-03_PGS_Foundation_Recovery.md
│  └─ AUDIT-RECOVERY-06_PGS_Validation_Program_Recovery.md
│
├─ character/
│  └─ AUDIT-RECOVERY-02_Character_Registry_Recovery.md
│
├─ sra/
│  └─ AUDIT-RECOVERY-01_SRA_Registry_Recovery.md
│
├─ vcavs/
│  └─ AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
│
└─ vpb/
   └─ AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
```

---

## 5. Main Consolidation Problems

### Problem A｜Repeated Governance Concepts

Repeated across multiple files:

```text
Truth Over Answer
No Fake Scores
No Canon Without Evidence
No Silent Mutation
Register / Freeze / Canon states
Third-party validation
Counterexample testing
```

Consolidation action:

```text
Move primary definition to governance atomic files.
Cross-link other modules to governance source.
Do not duplicate full definition in every module.
```

---

### Problem B｜PGS Foundation and PGS Validation Separation

PGS Foundation and PGS Validation are currently both in `registry/pgs/`.

This is acceptable, but future split should separate:

```text
registry/pgs/foundation/
registry/pgs/validation/
registry/pgs/cases/
```

Consolidation action:

```text
Keep recovery files in pgs root for now.
Create future atomic files inside subfolders.
```

---

### Problem C｜Alice Appears in Character and Governance

Alice appears in:

```text
Character Registry Recovery
VCA Governance Recovery
```

Reason:

```text
Character file = Alice as character / appearance / archetype anchor
Governance file = Alice as assistant persona naming rule
```

Consolidation action:

```text
Keep both, but cross-link them.
Do not merge into one file because they govern different layers.
```

---

### Problem D｜Use-Case-Based Variants Repeat Across VCAVS / VPB / Governance

Use-case-based variants appear in:

```text
VCAVS Recovery
VPB / VPOS Recovery
VCA Governance Recovery
```

Reason:

```text
VCAVS = visual package variants
VPB = deployment variants
Governance = architectural variant governance
```

Consolidation action:

```text
Create one future umbrella file:
registry/governance/Use_Case_Based_System_Variants_REGISTER.md

Then cross-link VCAVS / VPB specific variants to it.
```

---

### Problem E｜Pattern Contribution Appears in PGS Foundation and Validation

Pattern Contribution appears in:

```text
PGS Foundation Recovery
PGS Validation Program Recovery
```

Reason:

```text
Foundation = theoretical direction
Validation = worksheet / method direction
```

Consolidation action:

```text
Keep theoretical and validation layers separate.
Create cross-link between both.
```

---

## 6. Proposed Main Index Structure

Create a future main registry index:

```text
registry/INDEX.md
```

Recommended structure:

```text
# VCA Repository Registry Index

## Governance
- State Lifecycle
- Truth / Evidence Rules
- Repository Integrity
- Client Isolation
- Canon Rules

## PGS
- Foundation
- Validation
- Cases

## Character Registry
- Character Registry Definition
- Facial DNA Anchor
- Alice Anchor

## SRA
- Shape Recovery Architecture
- Hair Recovery
- Fish Scale Prevention
- HSD

## VCAVS / VCL
- VCL Category Registry
- VCL Numbered Codes
- VCAVS Packages
- Expansion Governance

## VPB / VPOS
- VPB Definition
- VPB Human Value Layer
- VPOS Governance
- Deployment Variants
```

---

## 7. Atomic Split Priority

### P0｜Governance Atomic Files

Priority reason:

Governance rules are referenced by all modules.

Create first:

```text
registry/governance/State_Lifecycle_FREEZE.md
registry/governance/Truth_Over_Answer_FREEZE.md
registry/governance/No_Fabricated_Score_FREEZE.md
registry/governance/No_Silent_Mutation_FREEZE.md
registry/governance/Evidence_Before_Canon_FREEZE.md
registry/governance/Repository_Update_Verification_FREEZE.md
registry/governance/Client_Project_Isolation_FREEZE.md
```

---

### P1｜PGS Foundation and Validation Atomic Files

Priority reason:

PGS is large and theory / method must stay separated.

Create:

```text
registry/pgs/foundation/Field_Model_Leading_Hypothesis_FREEZE.md
registry/pgs/foundation/External_Pattern_Field_FREEZE.md
registry/pgs/foundation/Internal_Pattern_Field_FREEZE.md
registry/pgs/foundation/Observer_Reconstruction_REGISTER.md
registry/pgs/validation/Observer_Swap_Test_REGISTER.md
registry/pgs/validation/Pattern_Field_Contribution_Worksheet_REGISTER.md
registry/pgs/validation/Counterexample_Testing_FREEZE.md
```

---

### P2｜Character Registry Atomic Files

Create:

```text
registry/character/Character_Registry_Definition_v0.1_FREEZE.md
registry/character/Character_Layer_Hierarchy_FREEZE.md
registry/character/Facial_DNA_Anchor_FREEZE.md
registry/character/Alice_Archetype_Lock_FREEZE.md
registry/character/Alice_Appearance_Anchor_FREEZE.md
```

---

### P3｜VCAVS / VCL Atomic Files

Create:

```text
registry/vcavs/VCL_Category_Registry_v0.1_FREEZE.md
registry/vcavs/VCL_Numbered_Code_Registry_v0.1_FREEZE.md
registry/vcavs/VCAVS_Package_Registry_v0.1_FREEZE.md
registry/vcavs/Style_Not_Subject_FREEZE.md
registry/vcavs/Expansion_Proposal_Rule_FREEZE.md
```

---

### P4｜SRA Atomic Files

Create:

```text
registry/sra/SRA_Definition_v0.2_FREEZE.md
registry/sra/Hair_Mass_First_FREEZE.md
registry/sra/Hero_Strand_Principle_FREEZE.md
registry/sra/Fish_Scale_Root_Cause_Audit_FREEZE.md
registry/sra/XF5_Fish_Scale_Prevention_FREEZE.md
registry/sra/HSD_Hierarchy_Sensitive_Density_REGISTER.md
```

---

### P5｜VPB / VPOS Atomic Files

Create:

```text
registry/vpb/VPB_Definition_FREEZE.md
registry/vpb/VPB_Human_Value_Layer_FREEZE.md
registry/vpb/VPB_Demonstration_Strategy_FREEZE.md
registry/vpb/VPOS_Governance_Pack_REGISTER.md
```

---

## 8. Cross-Link Map

### Governance → All Systems

```text
State Lifecycle
Evidence Before Canon
No Silent Mutation
Truth Over Answer
No Fabricated Score
Repository Update Verification
```

should be referenced by:

```text
PGS
SRA
Character Registry
VCAVS / VCL
VPB / VPOS
Art Module Bible updates
```

---

### PGS Foundation ↔ PGS Validation

```text
Pattern Field Contribution
Observer Reconstruction
Presence Distribution
Internal Pattern Field
```

must cross-link to:

```text
Observer Swap Test
Pattern Field Contribution Worksheet
Counterexample Testing
Third-party Verification
No Direct Presence Scoring
```

---

### Character Registry ↔ Alice Persona Governance

```text
Alice Appearance Anchor
Alice Archetype Lock
```

must cross-link to:

```text
Alice Persona Naming Rule
```

---

### VCAVS ↔ Character Registry

```text
Style ≠ Subject
Visual Style ≠ Character
VCAVS Must Not Override Character Registry
```

must cross-link to:

```text
Character Registry Definition
Facial DNA Anchor
Appearance Layer
```

---

### VPB ↔ PGS / Character / VCAVS

```text
VPB may use PGS-aware constraints
VPB may deploy Character Registry
VPB may call VCAVS packages
```

must cross-link to:

```text
PGS Presence Disclosure Boundary
Character Registry Identity Continuity
VCAVS Package Layer
```

---

## 9. Consolidation Execution Plan

Recommended order:

```text
Step 1. Create registry/INDEX.md
Step 2. Create P0 governance atomic files
Step 3. Create PGS foundation / validation subfolder files
Step 4. Create character registry atomic files
Step 5. Create VCAVS atomic files
Step 6. Create SRA atomic files
Step 7. Create VPB atomic files
Step 8. Add cross-links
Step 9. Audit duplicates
Step 10. Mark recovery files as source archives, not active primary definitions
```

---

## 10. Decision

**AUDIT-MERGE-01 Decision:** Register → Freeze

Reason:

The consolidation governance and execution plan are stable enough to guide repository maintenance.

This audit should be treated as the baseline consolidation rule for the post-recovery repository.

---

## 11. Final Verdict

Repository Consolidation Audit is accepted.

Current status:

```text
Recovery Wave completed.
Recovery files are protected historical records.
Next phase is atomic split, index creation, deduplication, and cross-linking.
No destructive merge is authorized.
```
