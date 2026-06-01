# FS-AUDIT-001｜Repository Structure & Naming Audit

Status: Register
Date: 2026-06-01
Type: Repository Governance Audit
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, GOV-TERM-001, GOV-TERM-002, GOV-REG-004

Legacy Working Name: AUDIT-FS-001
Canonical Name under GOV-FS-002: FS-AUDIT-001

---

## Purpose

Audit the current VCA Repository structure and naming after the repository folder / file governance rules were frozen.

This audit checks whether current files and folder usage follow the newly frozen principles:

```text
Concept ≠ Case ≠ Benchmark ≠ Evidence ≠ Governance
```

and

```text
[System]-[Type]-[Number]
```

---

## Scope

This audit reviews:

- Top-level repository folder organization
- Governance file placement
- Registry / case / benchmark separation
- Audit naming consistency
- Existing duplicate or competing folder roles
- Immediate migration risks

This audit does not rename or move files. It records findings and proposes a staged migration plan.

---

## Evidence Reviewed

- `INDEX.md`
- `README.md`
- `governance/repository-structure-and-naming-governance.md`
- `docs/repository-definition.md`
- `governance/status-definition.md`
- `docs/governance/ngs-namespace-governance-system.md`
- `docs/governance/lifecycle-status-rule.md`
- GitHub file search results for Markdown files across the repository

---

## Finding 01｜Current README and New FS Governance Are Not Yet Aligned

### Observation

`README.md` currently defines the core areas as:

```text
registry/
systems/
governance/
templates/
audits/
```

The newly frozen GOV-FS-001 structure defines:

```text
00_Governance
01_Registry
02_Research
03_Cases
04_Benchmarks
05_Evidence
06_Runtime
07_Archive
99_Sandbox
```

### Risk

The repository currently uses legacy folder names while the governance document freezes a numbered canonical structure.

### Verdict

Mismatch confirmed.

### Recommendation

Do not immediately move files. First create a migration map:

```text
governance/ → 00_Governance
docs/governance/ → 00_Governance or 02_Research depending on status
registry/ → 01_Registry
rfcs/ → 02_Research / Candidate Proposals
audits/ → 05_Evidence/Audits or keep as transitional audit folder
benchmarks/ → 04_Benchmarks
SRA/benchmarks/ → 04_Benchmarks/SRA
systems/ → 01_Registry/Systems or 02_Research/Systems depending on status
```

---

## Finding 02｜Governance Content Exists in Multiple Locations

### Observation

Governance-related content appears in at least:

```text
governance/
docs/governance/
INDEX.md Governance Summary
```

Examples include:

- `governance/status-definition.md`
- `docs/governance/lifecycle-status-rule.md`
- `docs/governance/ngs-namespace-governance-system.md`
- `governance/repository-structure-and-naming-governance.md`

### Risk

Governance records may drift because `governance/` and `docs/governance/` both appear to contain governance rules.

### Verdict

High-priority structure conflict.

### Recommendation

Define:

```text
governance/ = active governance rules and freeze/register governance records
docs/governance/ = explanatory documents only, or migrate into governance/
```

Long-term, use numbered folder migration to consolidate.

---

## Finding 03｜Benchmark Content Exists in Multiple Locations

### Observation

Benchmark-related files appear in:

```text
benchmarks/
SRA/benchmarks/
```

Examples include:

- `benchmarks/SRA-BM-01-seaside-golden-hour.md`
- `SRA/benchmarks/SRA-BM-CAND-002A_Cinema_Beach_Walk_Hair_Shape_Priority.md`

### Risk

SRA benchmarks can become split across general benchmarks and SRA-specific folders.

### Verdict

Confirmed benchmark folder fragmentation.

### Recommendation

Adopt a single benchmark route:

```text
04_Benchmarks/SRA/
04_Benchmarks/XF/
04_Benchmarks/VCAVS/
```

Until migration, `INDEX.md` must identify all benchmark locations to prevent orphan records.

---

## Finding 04｜Registry Content Mixes Registry, Recovery Audit, and Subdomain Foldering

### Observation

Registry-related content appears in:

```text
registry/
registry/sra/
registry/vcavs/
registry/vpb/
```

Some files inside subfolders are audit / recovery records rather than registry definitions, e.g.:

```text
registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md
registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
```

### Risk

Registry folders are mixing stable registry records with recovery audits.

### Verdict

Confirmed layer mixing.

### Recommendation

Recovery audits should eventually move to:

```text
05_Evidence/Audits/Recovery/
```

Registry folders should retain definitions, boundaries, mappings, and status records only.

---

## Finding 05｜Audit Naming Is Inconsistent

### Observation

The repository currently contains mixed audit naming styles:

```text
2026-05-31-...-audit.md
AUDIT-SRA-FAMILY-001-...
AUDIT-REPO-GAP-001.md
AUDIT-FS-ROOT-001-...
FS-AUDIT-001-...
```

### Risk

Audit records cannot be sorted or referenced consistently.

### Verdict

Confirmed naming inconsistency.

### Recommendation

Future audit records should use:

```text
[System]-AUDIT-[Number]-short-name.md
```

Examples:

```text
FS-AUDIT-001-repository-structure-and-naming-audit.md
HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md
SRA-AUDIT-001-family-repository-audit.md
```

Legacy files should not be renamed immediately until a migration map and redirect / alias policy exists.

---

## Finding 06｜Terminology Collision Was Correctly Detected Before Register

### Observation

Hero Shape Dominance was initially considered under the HSD acronym. Historical records already include HSD Research.

### Risk

New HSD naming could overwrite or confuse the historical HSD module, likely related to hair / detail structure research.

### Verdict

Governance correction was successful.

### Recommendation

Run:

```text
HSD-AUDIT-ROOT-001｜Original HSD Definition Audit
```

before any Hero Shape Candidate naming is promoted.

---

## Finding 07｜INDEX.md Is Now Updated but Needs Ongoing Enforcement

### Observation

`INDEX.md` now references the new repository governance file and includes Repository Governance Freeze records.

### Risk

If future records are created but not added to INDEX.md, INDEX First Principle will fail.

### Verdict

Current update is successful, but process enforcement is required.

### Recommendation

Every new file creation should include either:

1. Immediate INDEX update, or
2. Temporary Untracked notice with reason and next action.

---

## Immediate Action List

### P0｜Do Not Mass Rename Yet

Avoid large folder moves until alias and migration policy is defined.

### P1｜Create Migration Map

Create:

```text
FS-MAP-001-legacy-to-canonical-folder-map.md
```

### P2｜Run HSD Root Audit

Create / run:

```text
HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md
```

### P3｜Update README

Update README to reference the new `INDEX.md` and governance freeze rules, while marking current folders as transitional.

### P4｜Define Alias / Redirect Policy

Before any renaming, define how old file names remain discoverable.

---

## Decision

FS-AUDIT-001 confirms that repository structure and naming disorder exists and should be handled through staged governance migration, not immediate destructive reorganization.

Status: Register

Not Freeze: this is an audit record, not a finalized migration plan.

Next recommended record:

```text
FS-MAP-001｜Legacy to Canonical Folder Map
```
