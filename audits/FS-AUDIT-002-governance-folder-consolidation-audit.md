# FS-AUDIT-002｜Governance Folder Consolidation Audit

Status: Register
Date: 2026-06-01
Type: Repository Governance Audit
Related Map: `audits/FS-MAP-001-legacy-to-canonical-folder-map.md`
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, GOV-TERM-001, GOV-REG-004

---

## Purpose

Audit the current split between:

```text
governance/
docs/governance/
```

and define a non-destructive consolidation direction for governance records.

This audit does not move files.

---

## Reviewed Locations

### `governance/`

Files found:

```text
governance/update-rules.md
governance/archive-policy.md
governance/status-definition.md
governance/vpos-governance-pack-v0.1.md
governance/vcl-vcavs-governance.md
governance/google-sheets-quota-handling.md
governance/google-sheets-sync-plan.md
governance/zero-latent-vcavs-admission-rule.md
governance/repository-structure-and-naming-governance.md
governance/command_semantics.md
governance/registry_lifecycle.md
governance/github-sheets-source-of-truth.md
governance/research-integrity.md
```

### `docs/governance/`

Files found:

```text
docs/governance/lifecycle-status-rule.md
docs/governance/ngs-namespace-governance-system.md
```

---

## Finding 01｜Governance Folder Contains Active Governance Records

### Observation

`governance/` contains active rules, lifecycle semantics, repository update rules, source-of-truth rules, research integrity, command semantics, archive policy, and the newly frozen repository structure governance.

### Verdict

`governance/` is currently the active governance folder.

### Recommended Canonical Target

```text
00_Governance/
```

When migration begins, `governance/` should map primarily to `00_Governance/`.

---

## Finding 02｜docs/governance Contains Governance Core Candidates

### Observation

`docs/governance/` contains:

```text
docs/governance/lifecycle-status-rule.md
docs/governance/ngs-namespace-governance-system.md
```

Both are governance concepts, not ordinary documentation.

`lifecycle-status-rule.md` defines a lifecycle model:

```text
Research → Candidate → Validated → Freeze → Canon
```

`ngs-namespace-governance-system.md` defines NGS as a naming and namespace governance layer responsible for preventing naming drift, namespace collision, and system ambiguity.

### Risk

These files may be missed if governance updates only inspect `governance/`.

### Verdict

`docs/governance/` is not merely explanatory documentation. It contains governance core material.

### Recommendation

Mark both files as governance candidates for consolidation into `00_Governance/` after alias policy is created.

---

## Finding 03｜Lifecycle Definitions Are Duplicated Across Multiple Files

### Files involved

```text
governance/status-definition.md
governance/registry_lifecycle.md
governance/update-rules.md
docs/governance/lifecycle-status-rule.md
governance/command_semantics.md
```

### Observation

Several files define or partially define lifecycle / command semantics:

- Candidate / Register / Freeze / Canon definitions
- Normal lifecycle paths
- User command interpretation
- Evidence requirements
- No silent mutation

### Risk

Definitions may drift if one file is updated but others are not.

### Verdict

Lifecycle governance is fragmented.

### Recommendation

Create a single master lifecycle governance record in the future:

```text
GOV-LIFE-001-repository-lifecycle-governance.md
```

Legacy files should become references or historical subrecords.

No immediate merge should occur until text comparison and preservation policy are completed.

---

## Finding 04｜Namespace Governance Exists Outside Active Governance Folder

### Files involved

```text
docs/governance/ngs-namespace-governance-system.md
governance/repository-structure-and-naming-governance.md
governance/command_semantics.md
```

### Observation

NGS defines namespace governance responsibilities, while the newly frozen repository structure governance defines terminology collision and historical registry protection.

### Risk

NGS may become detached from new terminology collision rules if it remains in `docs/governance/` without cross-reference.

### Verdict

Namespace governance needs consolidation or explicit cross-linking.

### Recommendation

Create future consolidation record:

```text
GOV-NGS-001-namespace-governance-consolidation.md
```

or update NGS to reference GOV-TERM-001 / GOV-REG-004.

---

## Finding 05｜Some governance/ Files Are Domain-Specific Governance, Not Repository-Core Governance

### Examples

```text
governance/vcl-vcavs-governance.md
governance/vpos-governance-pack-v0.1.md
governance/zero-latent-vcavs-admission-rule.md
governance/google-sheets-sync-plan.md
```

### Observation

These are governance records, but they govern specific domains or workflows rather than the whole repository.

### Risk

If all governance records are placed flat under one folder, domain-specific rules may crowd repository-core governance.

### Recommendation

Future `00_Governance/` should contain subfolders:

```text
00_Governance/
├─ Core/
├─ Lifecycle/
├─ Namespace/
├─ RepositoryStructure/
├─ SourceOfTruth/
├─ ResearchIntegrity/
├─ DomainRules/
│  ├─ VCL_VCAVS/
│  ├─ VPOS/
│  └─ ZeroLatent/
└─ Templates/
```

---

## Finding 06｜Governance Status Levels Are Mixed

### Observation

Governance files include different stability levels:

- FREEZE baseline
- FREEZE
- Register
- Candidate
- Working rules without explicit status in some files

### Risk

Users may treat all governance files as equal authority.

### Recommendation

Every governance file should include:

```text
Status:
Type:
Scope:
Supersedes:
Related:
```

where possible.

---

## Recommended Consolidation Model

### Phase 0｜Current Phase

No movement. Audit only.

### Phase 1｜Index Clarification

Update `INDEX.md` to explicitly say:

```text
governance/ = active legacy governance folder
docs/governance/ = governance candidate / explanatory legacy folder
```

### Phase 2｜Alias Policy

Create:

```text
FS-ALIAS-001-legacy-path-alias-policy.md
```

### Phase 3｜Governance Master Records

Create candidate consolidation records:

```text
GOV-LIFE-001-repository-lifecycle-governance.md
GOV-NGS-001-namespace-governance-consolidation.md
```

### Phase 4｜Controlled Migration

Only after alias policy and master record review.

---

## File-Level Recommended Actions

| File | Current Role | Recommended Future Role |
|---|---|---|
| `governance/repository-structure-and-naming-governance.md` | Frozen repository governance | `00_Governance/RepositoryStructure/` |
| `governance/research-integrity.md` | Frozen research integrity governance | `00_Governance/ResearchIntegrity/` |
| `governance/registry_lifecycle.md` | Registry lifecycle semantics | Candidate input to `GOV-LIFE-001` |
| `governance/status-definition.md` | Status definitions | Candidate input to `GOV-LIFE-001` |
| `governance/update-rules.md` | Repository update rules | Candidate input to `GOV-LIFE-001` / Core governance |
| `governance/command_semantics.md` | Command semantics | Candidate input to `GOV-LIFE-001` / Command governance |
| `docs/governance/lifecycle-status-rule.md` | Lifecycle status rule candidate | Candidate input to `GOV-LIFE-001` |
| `docs/governance/ngs-namespace-governance-system.md` | Namespace governance candidate | Candidate input to `GOV-NGS-001` |
| `governance/vcl-vcavs-governance.md` | Domain governance | `00_Governance/DomainRules/VCL_VCAVS/` |
| `governance/vpos-governance-pack-v0.1.md` | Domain governance | `00_Governance/DomainRules/VPOS/` |
| `governance/zero-latent-vcavs-admission-rule.md` | Domain governance | `00_Governance/DomainRules/ZeroLatent/` |
| `governance/google-sheets-quota-handling.md` | Source-of-truth / sync governance | `00_Governance/SourceOfTruth/` |
| `governance/google-sheets-sync-plan.md` | Sync plan | `00_Governance/SourceOfTruth/` or `02_Research/SyncPlans/` depending on stability |
| `governance/github-sheets-source-of-truth.md` | Source-of-truth governance | `00_Governance/SourceOfTruth/` |
| `governance/archive-policy.md` | Archive governance | `00_Governance/Core/` or `00_Governance/Archive/` |

---

## Decision

FS-AUDIT-002 confirms that governance material is fragmented across `governance/` and `docs/governance/`.

The correct next step is not file movement, but creation of alias policy and master consolidation records.

Status: Register

Not Freeze: this audit is a finding record, not the final migration.

---

## Next Recommended Work

1. `FS-ALIAS-001｜Legacy Path Alias Policy`
2. `GOV-LIFE-001｜Repository Lifecycle Governance Consolidation`
3. `GOV-NGS-001｜Namespace Governance Consolidation`
4. `HSD-AUDIT-ROOT-001｜Original HSD Definition Audit`
