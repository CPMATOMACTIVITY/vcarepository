# GOV-NGS-001｜Namespace Governance Consolidation

Status: Register
Date: 2026-06-01
Type: Governance Consolidation Record
Related Governance: GOV-FS-001, GOV-FS-002, GOV-FS-003, GOV-TERM-001, GOV-TERM-002, GOV-REG-004
Related Audit: `audits/FS-AUDIT-002-governance-folder-consolidation-audit.md`

---

## Purpose

Consolidate namespace and naming governance for the VCA Repository.

This record protects the repository from:

- naming drift;
- abbreviation collision;
- namespace overlap;
- concept / case / benchmark / runtime confusion;
- silent renaming;
- historical registry overwrite.

This consolidation is especially relevant after the HSD / Hero Shape terminology collision event.

---

## Source Records

This consolidation draws from:

- `docs/governance/ngs-namespace-governance-system.md`
- `governance/repository-structure-and-naming-governance.md`
- `governance/command_semantics.md`
- `governance/update-rules.md`
- `INDEX.md`
- `audits/FS-AUDIT-001-repository-structure-and-naming-audit.md`
- `audits/FS-AUDIT-002-governance-folder-consolidation-audit.md`

---

## Definition

NGS = Namespace Governance System.

NGS is the naming and namespace governance layer for the VCA Repository.

Its responsibility is to prevent:

```text
Naming Drift
Namespace Collision
System Ambiguity
Runtime Collision
Registry Fragmentation
Definition Overwrite
```

---

## Core Principle

```text
Same name must not carry different system roles.
Different system roles must not silently share the same namespace.
```

A system, framework, case, benchmark, runtime, registry entry, and visual subject must not share the same namespace role unless explicitly defined by alias governance.

---

## Namespace Role Types

Every named item should be classified into one primary namespace role:

| Role | Meaning | Example |
|---|---|---|
| System | Major architecture or operating system | VCA, VPB, PGS |
| Governance | Rule or governance layer | GOV-FS-001, GOV-TERM-001 |
| Registry | Stable definition / boundary / mapping record | VCAVS Package Registry |
| Runtime | Execution or control layer | RT-PD-01, RT-LS-01 |
| Research | Active hypothesis or investigation | RESEARCH-00001 |
| Audit | Evidence / consistency / conflict review | FS-AUDIT-001 |
| Benchmark | Repeatable test / reference visual proof | SRA-BM-001 |
| Case | Specific observed or generated case | CASE-PGS-00001 |
| Character | Character identity record | CHAR-ALICE-001 |
| Anchor | Identity or continuity anchor | ANCHOR-FACE-DNA-01 |
| Package | Reusable command/style package | VCAVS-00001 |
| Command | Operational instruction semantics | Register, Freeze, Audit |
| Subject | Visual subject / motif / IP-like test target | Sazabi Queen, Alice |

---

## Prefix Governance

### Required Prefix Format

Future controlled entries should use:

```text
[System]-[Type]-[Number]
```

Examples:

```text
FS-AUDIT-001
GOV-LIFE-001
GOV-NGS-001
SRA-BM-001
HSD-AUDIT-ROOT-001
```

### Reserved Prefixes

The following prefixes are currently reserved or active:

```text
VCA
VPB
PGS
VCL
VCAVS
GOV
FS
SRA
HSD
HF
XF
BSD
CHAR
ANCHOR
RT
CASE
TEST
RUN
RFC
```

### Collision Rule

If a new item wants to use an existing prefix, it must pass a namespace audit before Register.

---

## Abbreviation Collision Rule

An abbreviation must not be reused for a new concept if it already exists in repository history.

Required check before using an abbreviation:

1. Search INDEX.md.
2. Search Registry files.
3. Search Governance files.
4. Search RFCs and Audits.
5. Search historical references.

If collision is found, create a Root Definition Audit.

---

## HSD Collision Case

### Event

A new phenomenon was temporarily named:

```text
Hero Shape Dominance
```

abbreviated as:

```text
HSD
```

However, repository history already contains:

```text
HSD Research
```

likely related to hair / high-frequency / structure-density research.

### Governance Decision

Hero Shape Dominance must not be registered as HSD until the original HSD definition is audited.

Temporary name:

```text
HSC｜Hero Shape Candidate
```

or another non-conflicting namespace.

Required audit:

```text
HSD-AUDIT-ROOT-001｜Original HSD Definition Audit
```

---

## Alias Governance

Aliases are allowed only when explicitly recorded.

Alias records must identify:

- canonical name;
- old name;
- alias type;
- reason;
- status;
- date;
- related audit.

Alias types:

```text
Legacy Alias
Translation Alias
Short Name
Deprecated Name
Temporary Working Name
User-facing Name
Internal Canonical Name
```

---

## Deprecated Name Governance

Deprecated names must not be deleted silently.

They should be preserved as:

```text
Deprecated Alias
```

with a pointer to the canonical name.

---

## Namespace Ownership

Each namespace prefix should have an owner domain.

Example:

| Prefix | Owner Domain |
|---|---|
| GOV | Repository Governance |
| FS | File / Folder Structure Governance |
| VCL | Visual Command Language |
| VCAVS | VCA Visual Style Packages |
| SRA | Style Retention Audit / Style Research Audit family |
| HSD | Pending Original Definition Audit |
| XF | Pattern / frequency governance research |
| BSD | Detail / structure control research |
| CHAR | Character Registry |
| ANCHOR | Anchor / Lock Registry |
| RT | Runtime Registry |

---

## Naming Lifecycle

New names follow:

```text
Working Name
↓
Candidate Name
↓
Namespace Audit
↓
Registered Name
↓
Freeze Name
↓
Canon Name
```

A working name is not a canonical name.

---

## Required Naming Audit Questions

Before Register, ask:

1. Does this name already exist?
2. Does this abbreviation already exist?
3. Is this a system, case, benchmark, runtime, or registry item?
4. Is this naming a phenomenon or a definition?
5. Is the name too broad?
6. Is the name tied to a specific subject when it should be general?
7. Does this name overwrite historical meaning?
8. Does this need an alias instead of a new name?
9. Should this be a sub-record under an existing namespace?
10. Does INDEX.md need to be updated?

---

## Relationship to GOV-TERM-001

GOV-TERM-001 handles terminology collision.

GOV-NGS-001 defines the broader namespace governance layer that prevents collision before it occurs.

---

## Relationship to GOV-FS-002

GOV-FS-002 defines file naming hierarchy.

GOV-NGS-001 defines semantic naming hierarchy.

Both must align.

---

## Relationship to Content Audit

Content audit must happen after naming governance because content classification depends on knowing what a name refers to.

Correct order:

```text
Naming / Namespace Governance
↓
Content Audit
↓
Definition Merge / Split
↓
Migration
```

---

## Decision

GOV-NGS-001 establishes namespace governance consolidation for the VCA Repository.

Status: Register

Not Freeze: original HSD definition and broader prefix registry still require audit.

---

## Next Recommended Work

1. `HSD-AUDIT-ROOT-001｜Original HSD Definition Audit`
2. `CONTENT-AUDIT-001｜Repository Content Layer Audit`
3. `GOV-NGS-002｜Prefix Registry and Alias Table`
4. README transitional folder update
