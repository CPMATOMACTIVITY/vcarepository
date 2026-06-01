# FS-MAP-001｜Legacy to Canonical Folder Map

Status: Register
Date: 2026-06-01
Type: Repository Structure Migration Map
Related Audit: `audits/FS-AUDIT-001-repository-structure-and-naming-audit.md`
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003

---

## Purpose

Define a non-destructive migration map from the current legacy VCA Repository folder structure to the canonical folder structure frozen under GOV-FS-001.

This map does **not** authorize immediate file movement.

It provides a controlled reference so future migration can avoid broken links, lost records, duplicate registries, or silent definition drift.

---

## Canonical Folder Structure

```text
VCARepository
├─ 00_Governance
├─ 01_Registry
├─ 02_Research
├─ 03_Cases
├─ 04_Benchmarks
├─ 05_Evidence
├─ 06_Runtime
├─ 07_Archive
└─ 99_Sandbox
```

---

## Migration Principle

```text
Do not move by filename alone.
Move by content function.
```

A file's destination must be determined by its role:

- Governance rule
- Registry definition
- Active research
- Case record
- Benchmark
- Evidence / audit / validation
- Runtime module
- Archive / superseded material
- Temporary sandbox

---

## Legacy → Canonical Folder Map

| Legacy Path | Canonical Target | Migration Status | Notes |
|---|---|---|---|
| `governance/` | `00_Governance/` | Candidate | Active governance rules and freeze/register governance records should migrate here. |
| `docs/governance/` | `00_Governance/` or `02_Research/` | Needs file-by-file audit | Governance rule files should move to `00_Governance`; explanatory or candidate research documents may move to `02_Research`. |
| `registry/` | `01_Registry/` | Candidate | Stable definitions, boundaries, mappings, and status records only. |
| `registry/sra/` | `01_Registry/SRA/` or `05_Evidence/Audits/Recovery/` | Needs file-by-file audit | Recovery audit files should not remain inside Registry long term. |
| `registry/vcavs/` | `01_Registry/VCAVS/` or `05_Evidence/Audits/Recovery/` | Needs file-by-file audit | Separate registry records from recovery audits. |
| `registry/vpb/` | `01_Registry/VPB/` or `05_Evidence/Audits/Recovery/` | Needs file-by-file audit | Separate registry records from recovery audits. |
| `systems/` | `01_Registry/Systems/` or `02_Research/Systems/` | Needs status audit | Frozen or registered definitions go to Registry; candidate explorations go to Research. |
| `rfcs/` | `02_Research/RFCs/` | Candidate | RFCs are candidate proposals / research records, not final registry entries. |
| `audits/` | `05_Evidence/Audits/` | Candidate | Audit records are evidence. Keep legacy folder until migration policy is created. |
| `reviews/` | `05_Evidence/Reviews/` | Candidate | Freeze reviews are evidence records. |
| `tests/` | `05_Evidence/Tests/` or `02_Research/Tests/` | Needs status audit | Test plans may be Research; completed runs and validation records are Evidence. |
| `benchmarks/` | `04_Benchmarks/` | Candidate | General benchmark records. |
| `SRA/benchmarks/` | `04_Benchmarks/SRA/` | Candidate | Consolidate SRA benchmark records under Benchmark layer. |
| `templates/` | `00_Governance/Templates/` | Candidate | Templates govern process and should live with governance. |
| `docs/evidence/` | `05_Evidence/Definitions/` | Candidate | Evidence layer definitions should be placed under Evidence unless they are governance rules. |
| `docs/atlas/` | `02_Research/Atlas/` or `01_Registry/Atlas/` | Needs status audit | Depends on whether records are candidate research or stable architecture definitions. |
| `vca/` | `01_Registry/VCA/` or `02_Research/VCA/` | Needs status audit | VCA documents must be separated by lifecycle status. |
| `docs/` | Split across canonical folders | Needs file-by-file audit | `docs/` is too broad and should be decomposed by content function. |

---

## Immediate Non-Destructive Policy

Until migration is explicitly approved:

1. Do not mass rename folders.
2. Do not delete legacy paths.
3. Do not move files without alias / redirect strategy.
4. Add new records using the new naming format where possible.
5. Update `INDEX.md` whenever a new tracked file is created.

---

## Alias / Redirect Requirement

Before any migration, create an alias policy for legacy paths.

Minimum requirements:

- Old path
- New canonical path
- Migration date
- Status
- Reason
- Whether old path remains as redirect / stub / archive

Recommended future file:

```text
FS-ALIAS-001-legacy-path-alias-policy.md
```

---

## High-Risk Areas

### 1. Governance Split

Current split:

```text
governance/
docs/governance/
```

Risk: duplicate or conflicting governance records.

Action: file-by-file governance audit required.

---

### 2. Benchmark Split

Current split:

```text
benchmarks/
SRA/benchmarks/
```

Risk: SRA benchmarks may become orphaned or duplicated.

Action: consolidate under `04_Benchmarks/SRA/` after alias policy.

---

### 3. Registry Recovery Audits Inside Registry

Current examples:

```text
registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md
registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
```

Risk: Registry layer mixes definitions with evidence/audit files.

Action: move recovery audits to Evidence/Audits/Recovery during migration.

---

### 4. Naming Style Drift

Current mixed examples:

```text
2026-05-31-...-audit.md
AUDIT-SRA-FAMILY-001-...
AUDIT-REPO-GAP-001.md
FS-AUDIT-001-...
```

Canonical future format:

```text
[System]-[Type]-[Number]-short-name.md
```

---

## Recommended Migration Phases

### Phase 0｜Freeze Current State

No movement. Create maps and audits only.

Status: Current phase.

---

### Phase 1｜Governance Consolidation Plan

Audit:

```text
governance/
docs/governance/
```

Output:

```text
FS-AUDIT-002-governance-folder-consolidation-audit.md
```

---

### Phase 2｜Benchmark Consolidation Plan

Audit:

```text
benchmarks/
SRA/benchmarks/
```

Output:

```text
FS-AUDIT-003-benchmark-folder-consolidation-audit.md
```

---

### Phase 3｜Registry Cleanup Plan

Audit registry folders for non-registry files.

Output:

```text
FS-AUDIT-004-registry-layer-cleanup-audit.md
```

---

### Phase 4｜Alias / Redirect Policy

Create:

```text
FS-ALIAS-001-legacy-path-alias-policy.md
```

---

### Phase 5｜Controlled Migration

Only after Phases 1–4 are complete.

---

## Decision

FS-MAP-001 establishes a controlled migration map and confirms that the repository should enter a staged migration process rather than immediate structural rewriting.

Status: Register

Not Freeze: this map may be updated after file-by-file audits.

Next recommended work:

1. `FS-AUDIT-002-governance-folder-consolidation-audit.md`
2. `HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md`
3. README transitional folder update
