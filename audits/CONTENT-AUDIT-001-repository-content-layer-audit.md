# CONTENT-AUDIT-001｜Repository Content Layer Audit

Status: Register
Date: 2026-06-01
Type: Repository Content Layer Audit
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, GOV-NGS-001, GOV-LIFE-001, GOV-REG-004
Related Records:

- `audits/FS-AUDIT-001-repository-structure-and-naming-audit.md`
- `audits/FS-MAP-001-legacy-to-canonical-folder-map.md`
- `audits/FS-AUDIT-002-governance-folder-consolidation-audit.md`
- `audits/FS-ALIAS-001-legacy-path-alias-policy.md`
- `audits/HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md`

---

## Purpose

Audit repository content by function layer before any migration.

The goal is not to move files, but to classify whether current content is:

```text
Governance
Registry
Research
Audit
Benchmark
Evidence
Runtime / Control Layer
Case
Template
Canon / Freeze / Register Index
Archive / Recovery
```

This audit follows the principle:

```text
Content function determines layer.
Path alone does not determine meaning.
```

---

## Scope

This audit reviews representative repository records found through GitHub search and direct file inspection.

The repository is larger than the current tool response budget, so this is a first-pass layer audit, not an exhaustive file-by-file migration map.

---

## Evidence Reviewed

Representative files reviewed or identified:

- `INDEX.md`
- `README.md`
- `registry/canon.md`
- `registry/freeze.md`
- `registry/register.md`
- `registry/style-research.md`
- `registry/runtime-registry.md`
- `registry/anchor-registry.md`
- `registry/measurement-foundation.md`
- `registry/core-production-knowledge.md`
- `vca/canon/graphic-native-canon-v1.md`
- `control-layers/density-silence/vca-hsd-hair-silence-density-system.md`
- `research/VCA/XF/XF-Validation-Arc2.md`
- `benchmarks/SRA-BM-01-seaside-golden-hour.md`
- `benchmarks/SRA-PG-02R2-shape-dominance-overshoot.md`
- `SRA/benchmarks/SRA-BM-CAND-002A_Cinema_Beach_Walk_Hair_Shape_Priority.md`
- `registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md`
- `registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md`
- `registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md`
- `registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md`
- `registry/governance/AUDIT-MERGE-01_Repository_Consolidation_Audit.md`
- `docs/repository-definition.md`
- `docs/evidence/evd-evidence-layer-definition.md`
- `theory/theory-bible-v1/README.md`

---

## Content Layer Definitions Used

### Governance

Rules, lifecycle, source-of-truth, naming, archive, process, research integrity.

### Registry

Definitions, boundaries, mappings, status records, canonical controlled entries.

### Research

Active hypotheses, experiments, investigation arcs, candidate theories.

### Audit / Evidence

Records that evaluate, verify, compare, or support decisions.

### Benchmark

Repeatable reference cases, visual proof sets, style / system test baselines.

### Runtime / Control Layer

Operational modules, control layers, execution systems.

### Case

Specific case study, subject-specific observation, one-off but reusable case record.

### Template

Reusable record structure.

### Archive / Recovery

Historical, superseded, recovery, or reconstruction records.

---

## Finding 01｜Path Does Not Reliably Indicate Content Layer

### Observation

Several files sit in paths that do not fully match their content function.

Examples:

| File | Current Path | Content Function |
|---|---|---|
| `registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md` | Registry | Recovery Audit / Evidence |
| `registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md` | Registry | Recovery Audit / Evidence |
| `registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md` | Registry | Recovery Audit / Evidence |
| `registry/governance/AUDIT-MERGE-01_Repository_Consolidation_Audit.md` | Registry/Governance | Audit / Evidence |
| `vca/canon/graphic-native-canon-v1.md` | VCA/Canon | Canon-like definition record |
| `control-layers/density-silence/vca-hsd-hair-silence-density-system.md` | Control Layers | Runtime / Control Layer |

### Risk

Migration based on folder names alone will misclassify records.

### Verdict

Confirmed.

### Recommendation

Any migration must use content-function classification first.

---

## Finding 02｜Canon Records Are Split Across Different Canon Models

### Observation

`registry/canon.md` states:

```text
_No canon entries added during repository initialization._
```

However, `vca/canon/graphic-native-canon-v1.md` states:

```text
Canon phase established.
```

### Risk

Repository-level Canon and subsystem Canon are currently not reconciled.

This may cause ambiguity:

- Is Graphic Native Canon a repository Canon?
- Is it a VCA subsystem Canon?
- Is it a local canon phase rather than full repository Canon?

### Verdict

High-priority content status conflict.

### Recommendation

Create:

```text
CANON-AUDIT-001｜Repository Canon Status Reconciliation
```

Until then, treat `vca/canon/graphic-native-canon-v1.md` as:

```text
Subsystem Canon Claim / Requires Repository Canon Reconciliation
```

not automatically repository-wide Canon.

---

## Finding 03｜Control Layers Are Not Fully Reflected in Runtime / Registry Indexing

### Observation

`control-layers/density-silence/vca-hsd-hair-silence-density-system.md` is a frozen HSD module.

It defines:

```text
VCA-HSD｜Hair Silence Density System
Status: Freeze
Module Family: VCA Density / Silence Control Layer
```

But `INDEX.md` mainly lists `RESEARCH-00001｜HSD Research`, not the frozen control-layer module as a runtime/control-layer entry.

### Risk

A frozen control-layer module can be missed because it lives outside runtime registry and core production knowledge registry.

### Verdict

Confirmed.

### Recommendation

Create or update:

```text
HSD-REG-001｜Hair Silence Density System Registry Entry
```

or add a `Control Layer Registry` section.

---

## Finding 04｜Measurement Foundation Is Correctly Registry-like but Also Governance-like

### Observation

`registry/measurement-foundation.md` defines measurement prerequisites before observations can become formal scores, validated theory, or Canon.

It contains protocol-like rules:

```text
No score may be created unless a measurement entry includes definition, observable variables, measurement method, repeat protocol, failure conditions, and evidence record format.
```

### Risk

Measurement Foundation is both Registry and Governance adjacent.

### Verdict

It may remain in Registry if treated as a measurement registry, but it should be cross-linked from Governance / Research Integrity.

### Recommendation

Add to future content map as:

```text
Primary: Registry / Measurement Foundation
Secondary: Governance / Research Integrity support
```

---

## Finding 05｜Benchmarks Are Split Across Multiple Benchmark Domains

### Observation

Benchmark files appear in:

```text
benchmarks/
SRA/benchmarks/
```

### Risk

Benchmark evidence can become orphaned or duplicated.

### Verdict

Confirmed from FS-MAP-001 and search results.

### Recommendation

Future canonical content layer:

```text
04_Benchmarks/SRA/
04_Benchmarks/XF/
04_Benchmarks/VCAVS/
04_Benchmarks/HSD/
```

Do not move until alias policy is applied.

---

## Finding 06｜Recovery Audits Should Not Remain as Registry Content Long Term

### Observation

Multiple recovery audit files are located under `registry/` subfolders.

Examples:

```text
registry/sra/AUDIT-RECOVERY-01_SRA_Registry_Recovery.md
registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
registry/vpb/AUDIT-RECOVERY-05_VPB_VPOS_Recovery.md
registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
```

### Risk

Registry becomes a mix of definitions and evidence/recovery history.

### Verdict

Confirmed.

### Recommendation

Future target:

```text
05_Evidence/Audits/Recovery/
```

with redirect stubs if files are moved.

---

## Finding 07｜Theory / Research / Registry Boundaries Need Review

### Observation

Theory-related records appear in:

```text
registry/theory-bible-v1.md
theory/theory-bible-v1/README.md
registry/vca/DFT-CAND-01_Density_Field_Theory.md
registry/vca/DFT-README-01_Density_Field_Theory_Notes.md
```

### Risk

Candidate theory, theory bible, and registry records may be mixed.

### Verdict

Needs dedicated theory content audit.

### Recommendation

Create later:

```text
CONTENT-AUDIT-002｜Theory and Research Layer Audit
```

---

## Finding 08｜Some Current Paths Are Useful Transitional Buckets

### Observation

Current legacy folders such as `audits/`, `rfcs/`, `registry/`, and `governance/` still provide useful discoverability.

### Risk

Aggressive migration may reduce discoverability before the canonical map is complete.

### Verdict

Do not move yet.

### Recommendation

Maintain transitional status while building:

- alias records;
- content map;
- prefix registry;
- canonical folder pilot.

---

## Content Classification Summary

| Content Family | Current Paths | Content Function | Risk |
|---|---|---|---|
| Governance | `governance/`, `docs/governance/` | Governance | Medium-high fragmentation |
| Registry | `registry/` | Registry + mixed recovery/audit | High layer mixing |
| RFCs | `rfcs/` | Research proposals | Low-medium |
| Audits | `audits/`, some `registry/*/AUDIT-*` | Evidence / audit | High split |
| Benchmarks | `benchmarks/`, `SRA/benchmarks/` | Benchmark | High split |
| Control Layers | `control-layers/` | Runtime / control layer | Needs registry link |
| VCA Canon | `vca/canon/` | Subsystem canon claim | Needs canon reconciliation |
| Theory | `theory/`, `registry/theory-*`, `registry/vca/DFT-*` | Theory / research / registry mix | Needs dedicated audit |
| Measurement | `registry/measurement-foundation.md` | Measurement registry + governance support | Needs cross-link |

---

## Recommended Next Actions

### P0｜No Migration Yet

Do not move files until content map and alias policy are applied.

### P1｜Create Canon Reconciliation Audit

```text
CANON-AUDIT-001-repository-canon-status-reconciliation.md
```

### P2｜Create Prefix Registry and Alias Table

```text
GOV-NGS-002-prefix-registry-and-alias-table.md
```

### P3｜Create HSD Registry Entry or Control Layer Registry

```text
HSD-REG-001-hair-silence-density-system-registry-entry.md
```

or:

```text
CONTROL-REG-001-control-layer-registry.md
```

### P4｜Audit Theory / Research Layer

```text
CONTENT-AUDIT-002-theory-and-research-layer-audit.md
```

### P5｜README Transitional Status Update

README should state that current folders are transitional legacy paths and INDEX.md is SSOT.

---

## Decision

CONTENT-AUDIT-001 confirms that the repository's main issue is not only folder naming, but content-layer mixing.

The repo should proceed with controlled content classification before migration.

Status: Register

Not Freeze: this is a first-pass audit and not an exhaustive file-by-file classification.

---

## Next Recommended Work

1. `GOV-NGS-002｜Prefix Registry and Alias Table`
2. `CANON-AUDIT-001｜Repository Canon Status Reconciliation`
3. `HSD-REG-001｜Hair Silence Density System Registry Entry`
4. `CONTENT-AUDIT-002｜Theory and Research Layer Audit`
5. README transitional folder update
