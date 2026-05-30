# VCL / VCAVS Governance Rules

Status: FREEZE baseline
Date: 2026-05-31
System: VCA｜Visual Control Architecture

## 1. Terminology Stability

Frozen names, definitions, boundaries, governance rules, and mappings must not be silently changed.

Any proposed update must enter Candidate Revision first, then proceed through:

```text
Candidate → Audit → Register → Freeze → Canon
```

## 2. VCAVS / VCL Separation

VCAVS = VCA Visual Style = Predefined VCL Package.

VCL = Visual Command Language = execution command layer.

VCAVS stores reusable VCL mappings. VCL defines concrete visual control commands. Runtime defines the current execution context or task state.

## 3. Registry Add / Remove Rule

New registry items must enter Candidate status first.

Existing Register / Freeze / Canon entries must not be deleted directly. They may be marked:

- Deprecated
- Superseded
- Rejected
- Archived

Replacement requires a versioned candidate, for example:

```text
VCAVS-00001 v2 Candidate
B5 v2 Candidate
```

## 4. Expansion Proposal Rule

Atlas / Alice may proactively propose new VCL codes or VCAVS package entries when any of the following occurs:

- recurring visual pattern
- tested combination suitable for reuse
- project need not covered by current registry
- gap in existing VCL / VCAVS system

Proposal never means automatic registration.

## 5. Batch Backfill Guideline

Batch operations are allowed when multiple records belong to the same repository workstream, such as Core Production Knowledge Backfill.

Batch operations may include:

- multiple RFC creations
- multiple audit records
- multiple Register-level entries
- one shared registry update
- one shared INDEX update

Batch operations must not:

- silently mutate existing Freeze or Canon records
- promote multiple items to Freeze without individual review
- mix unrelated systems without clear scope
- bypass RFC / Audit requirements

Each item in a batch must still preserve its own:

- ID
- Name
- Status
- Definition
- Boundary
- Risk
- Source RFC
- Source Audit

Freeze decisions must remain item-by-item, even when RFC / Audit / Register work is batched.

## 6. New VCL Candidate Requirements

A new VCL candidate must include:

- Code Candidate
- Name
- Category
- Definition
- Function / Purpose
- Boundary
- Expected Effect
- Risk
- Use Case / Evidence
- Status

VCL additions must fit existing A/B/C/D/E/F/G/X categories, or trigger a new category audit.

## 7. New VCAVS Candidate Requirements

A new VCAVS candidate must include:

- VCAVS ID Candidate
- Name
- VCL Mapping
- Function / Purpose
- Boundary
- Use Case / Evidence
- Status

VCAVS additions must include reproducible VCL Mapping and must not store long prompts.

## 8. No Silent Mutation

The following must never be changed without audit trail:

- Name
- Definition
- Boundary
- VCL Mapping
- Status
- Version

Every change requires:

- Change Reason
- Old Version
- New Candidate
- Evidence / Use Case
- Audit Decision
