# GOV-NGS-002｜Prefix Registry and Alias Table

Status: Register
Date: 2026-06-01
Type: Namespace Governance Registry
Related Governance: GOV-NGS-001, GOV-FS-002, GOV-TERM-001, GOV-REG-004
Related Audits:

- `audits/HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md`
- `audits/CONTENT-AUDIT-001-repository-content-layer-audit.md`

---

## Purpose

Create a centralized prefix registry and alias table for the VCA Repository.

This record prevents:

- abbreviation collision;
- silent namespace reuse;
- subject / system / runtime confusion;
- registry fragmentation;
- accidental redefinition of existing acronyms.

---

## Governance Principle

```text
A prefix is not just a label.
A prefix owns a namespace role.
```

A new item may not use an existing prefix unless its role matches the prefix owner domain or it passes namespace audit.

---

## Prefix Registry v0.1

| Prefix | Owner Domain | Role Type | Status | Notes |
|---|---|---|---|---|
| VCA | Visual Control Architecture | System | Active / Freeze name | Core visual control architecture. |
| VPB | Visual / Perception Blueprint | System | Register | System definition registered, not Freeze. |
| PGS | Presence / Pattern Governance research system | System / Research | Register | Active research architecture; definition still under validation. |
| VCL | Visual Command Language | Registry / Execution Layer | Freeze baseline | Category and numbered code registry frozen v0.1. |
| VCAVS | VCA Visual Style | Package Layer | Freeze baseline | Predefined VCL package layer. |
| GOV | Repository Governance | Governance | Active | Governance rules and consolidation records. |
| FS | File / Folder Structure Governance | Governance / Audit | Active | Repository structure, migration, alias and file naming. |
| NGS | Namespace Governance System | Governance | Register | Naming / namespace governance layer. |
| LIFE | Lifecycle Governance | Governance | Register | Lifecycle states and command semantics. |
| SRA | Style Retention / Style Research Audit Family | Benchmark / Research | Register | Requires future definition tightening. |
| HSD | Hair Silence Density / Historical HSD Research | Control Layer / Research | Reserved | Do not reuse for Hero Shape. Root audit completed. |
| HF | High Frequency Research | Research | Register | High-frequency detail research. |
| XF | Visual Organization / Pattern Governance Research | Control / Research | Active Research | XF Arc 2 suggests organization layer, not detail reduction. |
| BSD | Big Shape / Background / Base Silence Density | Control Layer | Active / Historical | Related to density / silence control. |
| DFT | Density Field Theory | Research / Theory | Candidate | Located in registry/vca currently; needs theory audit. |
| CHAR | Character Registry | Registry | Register | Character identity records. |
| ANCHOR | Anchor / Lock Registry | Registry | Register | Identity / continuity anchors. |
| RT | Runtime Registry | Runtime | Register | Runtime modules. |
| CASE | Case Study | Case / Evidence | Active | Case-specific records. |
| TEST | Test Protocol / Test Record | Test / Evidence | Active | Tests and test plans. |
| RUN | Test Run | Evidence | Active | Specific run records. |
| RFC | Request for Comment | Research / Proposal | Active | Candidate proposals and review pipeline. |
| BM | Benchmark | Benchmark | Type Code | Should usually appear as `[System]-BM-[Number]`. |
| AUDIT | Audit | Evidence | Legacy Type Prefix | Future canonical form prefers `[System]-AUDIT-[Number]`. |
| CANON | Canon Record | Status / Registry | Controlled | Requires reconciliation with subsystem canon claims. |
| FREEZE | Freeze Record | Status / Review | Controlled | Use via freeze review / lifecycle governance. |
| REG | Registry Entry | Registry | Type Code | Use as type code, not broad prefix when possible. |
| MF | Measurement Foundation | Registry / Measurement | Register | Measurement foundation registry prefix candidate. |
| PBAR | Presence-Based Assistance Risk Model | Research-only | Research / Test | Research-only, not canon. |
| VPOS | Visual Operating Plan / Governance Pack | Governance / Production Layer | Register / Needs audit | Domain governance record exists. |
| HSC | Hero Shape Candidate | Temporary Candidate Alias | Candidate | Safe temporary name after HSD collision. |
| VSH | Visual Shape Hierarchy | Candidate Future Name | Candidate | Possible future name for Hero Shape phenomenon. |

---

## Alias Table v0.1

| Alias / Old Name | Canonical / Preferred Name | Alias Type | Status | Notes |
|---|---|---|---|---|
| Hero Shape Dominance as HSD | HSC or future VSH | Deprecated working name | Blocked | Collides with HSD / Hair Silence Density. |
| HSC | Hero Shape Candidate | Temporary working name | Active Candidate | Use until naming audit selects final name. |
| VSH | Visual Shape Hierarchy | Proposed future name | Candidate | Better fit for whole-image shape hierarchy. |
| AUDIT-FS-001 | FS-AUDIT-001 | Legacy working name | Corrected | GOV-FS-002 requires `[System]-Type-Number`. |
| AUDIT-HSD-ROOT-001 | HSD-AUDIT-ROOT-001 | Legacy working name | Corrected | Canonical audit name now indexed. |
| Atlas | Alice | Persona naming preference | Active context preference | Alice is assistant persona for VCA/VPB/PGS; Atlas remains architecture/system term. |
| Facial Registry | Facial DNA Anchor | User synonym | Active alias | User clarified future mentions of Facial Registry mean Facial DNA Anchor. |
| Facial DNA | Facial DNA Anchor | User synonym | Active alias | Same as above. |
| Google Sheets Repository | GitHub as source of truth + Sheets dashboard | Deprecated source-of-truth wording | Controlled | GitHub wins if conflict. |

---

## Reserved / High-Risk Prefixes

### HSD

Reserved for:

```text
Hair Silence Density System
Historical HSD Research
```

Do not use for:

```text
Hero Shape Dominance
```

### CANON

High-risk because repository-level Canon and subsystem Canon may differ.

Requires:

```text
CANON-AUDIT-001｜Repository Canon Status Reconciliation
```

### SRA

Needs definition tightening because usage includes Style Retention Audit / Style Research Audit family and benchmark records.

### XF / BSD / HSD

These must not be flattened into generic detail-control sliders.

Current working distinction:

```text
BSD = Big Shape / Background / Base Silence Density
HSD = Hair Silence Density
XF = Visual Organization / Pattern Governance research
```

---

## Prefix Creation Rules

### NGS-R01｜Prefix Proposal Requirement

New prefix proposals must include:

- prefix;
- full name;
- owner domain;
- role type;
- boundary;
- collision search result;
- alias needs;
- status.

---

### NGS-R02｜No Prefix Reuse Without Audit

If a prefix exists, it cannot be reused for a new meaning without namespace audit.

---

### NGS-R03｜Working Names Must Be Marked

Working names must be labelled:

```text
Working Name
Temporary Alias
Candidate Name
```

They must not be treated as registered names.

---

### NGS-R04｜Subject Names Are Not System Prefixes

Subjects such as Alice, Sazabi Queen, Yang Guifei, Zeong Queen, etc. must not become system prefixes unless a separate registry namespace is created.

---

### NGS-R05｜Type Codes Are Not Always Prefixes

Codes such as BM, AUDIT, REG, CASE, RUN may be type codes rather than owner prefixes.

Preferred future format:

```text
[System]-[Type]-[Number]
```

Example:

```text
SRA-BM-001
FS-AUDIT-001
HSD-AUDIT-ROOT-001
```

---

## Immediate Follow-up Items

1. `CANON-AUDIT-001｜Repository Canon Status Reconciliation`
2. `HSD-REG-001｜Hair Silence Density System Registry Entry`
3. `CONTENT-AUDIT-002｜Theory and Research Layer Audit`
4. Review SRA prefix definition and boundary
5. Decide final name for Hero Shape phenomenon: HSC vs VSH vs HSL/VHL

---

## Decision

GOV-NGS-002 establishes the first prefix registry and alias table.

Status: Register

Not Freeze: prefix ownership still requires more full-repository audit and future expansion.
