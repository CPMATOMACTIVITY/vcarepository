---
ID: RGA-MIG-003R-F1
Title: Wave 1 Legacy Mapping Backfill
Owner: Governance
Stage: Migration
Type: MAP
Status: Register
Version: 1.0
Created: 2026-06-01
LastUpdated: 2026-06-01
Related:
  - RGA-MIG-003R
  - RGA-MIG-003A
  - RGA-MIG-003B
  - RGA-MIG-003C
  - RGA-MIG-003D
  - RGA-MIG-003E
  - RGA-MIG-003F
  - RGA-MIG-003G
  - RGA-MIG-003H
Notes: Centralized legacy-to-V2 mapping for Wave 1 migrated records. This file does not delete or replace V1 sources.
---

# RGA-MIG-003R-F1｜Wave 1 Legacy Mapping Backfill

## Status

Register

## Purpose

This file backfills a centralized V1-to-V2 mapping for Wave 1 migration records.

Wave 1 used SourcePath metadata inside migrated files. This file provides a single searchable migration map.

---

## Mapping Rule

```yaml
V1_Source:
V2_Destination:
Owner:
Stage:
Status:
MigrationDecision:
Notes:
```

---

# Wave 1A｜BSD

## BSD-DEF-001

```yaml
V1_Source:
  - governance/GOV-NGS-002-prefix-registry-and-alias-table.md
  - audits/HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md
V2_Destination: VCARepository_V2/01_Registry/BSD/BSD-DEF-001.md
Owner: BSD
Stage: Registry
Status: Register
MigrationDecision: Migrated as BSD definition record. USE deferred until validation.
Notes: BSD identity recovered from prefix registry and HSD root audit relationship evidence.
```

## BSD-BND-001

```yaml
V1_Source:
  - governance/GOV-NGS-002-prefix-registry-and-alias-table.md
  - audits/HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md
V2_Destination: VCARepository_V2/01_Registry/BSD/BSD-BND-001.md
Owner: BSD
Stage: Registry
Status: Register
MigrationDecision: Migrated as BSD boundary record.
Notes: BSD boundary distinguishes BSD from HSD, XF, SRA, VCAVS, and style package records.
```

## BSD-REG-001

```yaml
V1_Source:
  - governance/GOV-NGS-002-prefix-registry-and-alias-table.md
  - audits/HSD-AUDIT-ROOT-001-original-hsd-definition-audit.md
V2_Destination: VCARepository_V2/01_Registry/BSD/BSD-REG-001.md
Owner: BSD
Stage: Registry
Status: Register
MigrationDecision: Migrated as BSD registry container record.
Notes: Usage field deferred pending BSD validation / operational level audit.
```

---

# Wave 1B｜VCAVS / VCL

## VCL-DEF-001

```yaml
V1_Source:
  - registry/vcl-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCL-DEF-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCL definition record.
Notes: VCL = VCA Visual Command Language / execution command layer.
```

## VCL-BND-001

```yaml
V1_Source:
  - registry/vcl-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCL-BND-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCL boundary record.
Notes: VCL is not prompt, runtime, subject, worldbuilding, presence theory, or Character Registry.
```

## VCL-CAT-001

```yaml
V1_Source: registry/vcl-registry-v0.1.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCL-CAT-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCL category registry record.
Notes: A/B/C/D/E/F/G/X are Freeze baseline categories; P is Register / not Freeze.
```

## VCL-CODE-001

```yaml
V1_Source: registry/vcl-registry-v0.1.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCL-CODE-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCL numbered code registry record.
Notes: Preserves frozen baseline codes and P-series Register codes.
```

## VCL-REG-001

```yaml
V1_Source:
  - registry/vcl-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCL-REG-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCL registry container record.
Notes: Keeps VCL identity separate from VCAVS.
```

## VCAVS-DEF-001

```yaml
V1_Source:
  - registry/vcavs-package-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCAVS-DEF-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCAVS definition record.
Notes: VCAVS = Predefined VCL Package / Package Layer / Fast Access Package.
```

## VCAVS-BND-001

```yaml
V1_Source:
  - registry/vcavs-package-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCAVS-BND-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCAVS boundary record.
Notes: VCAVS is not long prompt, runtime, Character DNA, Presence, Worldbuilding, or Subject.
```

## VCAVS-PKG-001

```yaml
V1_Source: registry/vcavs-package-registry-v0.1.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCAVS-PKG-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCAVS package registry record.
Notes: Preserves VCAVS-00001 through VCAVS-00008 and Premium Graphic Character Style freeze package.
```

## VCAVS-REG-001

```yaml
V1_Source:
  - registry/vcavs-package-registry-v0.1.md
  - registry/vcavs/AUDIT-RECOVERY-04_VCAVS_VCL_Governance_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/VCAVS/VCAVS-REG-001.md
Owner: VCAVS
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as VCAVS registry container record.
Notes: Keeps VCAVS Package Layer separate from VCL Execution Layer.
```

---

# Wave 1C｜Character Registry Core

## CHAR-DEF-001

```yaml
V1_Source:
  - registry/character_registry_definition_v0.1.md
  - registry/character/AUDIT-RECOVERY-02_Character_Registry_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-DEF-001.md
Owner: Character
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as Character Registry v0.1 definition record.
Notes: v0.1 is Freeze baseline / not Canon.
```

## CHAR-BND-001

```yaml
V1_Source:
  - registry/character_registry_definition_v0.1.md
  - registry/character/AUDIT-RECOVERY-02_Character_Registry_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-BND-001.md
Owner: Character
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as Character Registry boundary record.
Notes: Defines Character Registry as identity persistence system, not prompt bank / style guide / single-image reference.
```

## CHAR-HIER-001

```yaml
V1_Source:
  - registry/character_registry_definition_v0.1.md
  - registry/character/AUDIT-RECOVERY-02_Character_Registry_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-HIER-001.md
Owner: Character
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as Character Layer Hierarchy record.
Notes: Preserves v0.1 hierarchy from World Layer through Relational Layer.
```

## CHAR-ANCHOR-FACIAL-001

```yaml
V1_Source:
  - registry/character_registry_definition_v0.1.md
  - registry/character/AUDIT-RECOVERY-02_Character_Registry_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-ANCHOR-FACIAL-001.md
Owner: Character
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as Facial DNA Anchor terminology record.
Notes: Facial DNA / Facial Registry should mean Facial DNA Anchor.
```

## CHAR-SCHEMA-002

```yaml
V1_Source:
  - rfcs/RFC-20260601-character-registry-v0.2.md
  - audits/2026-06-01-character-registry-v0.2-audit.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-SCHEMA-002.md
Owner: Character
Stage: Registry
Status: Register
MigrationDecision: Migrated as Character Registry v0.2 schema direction.
Notes: v0.2 is Register / not Freeze and must not overwrite v0.1.
```

## CHAR-REG-001

```yaml
V1_Source:
  - registry/character_registry_definition_v0.1.md
  - registry/character/AUDIT-RECOVERY-02_Character_Registry_Recovery.md
V2_Destination: VCARepository_V2/01_Registry/Character/CHAR-REG-001.md
Owner: Character
Stage: Registry
Status: Freeze
MigrationDecision: Migrated as Character Registry container record.
Notes: Links definition, boundary, hierarchy, Facial DNA Anchor, and v0.2 schema direction.
```

---

# Wave 1D｜Governance Atomic Records

## GOV-TRUTH-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-TRUTH-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Truth Over Answer Rule.
```

## GOV-SCORE-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-SCORE-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: No Fabricated Score Rule.
```

## GOV-MUTATION-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-MUTATION-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: No Silent Mutation Rule.
```

## GOV-REPO-VERIFY-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-REPO-VERIFY-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Repository Update Verification Rule.
```

## GOV-CANON-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-CANON-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Evidence Before Canon Rule.
```

## GOV-CLIENT-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-CLIENT-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Client Project Isolation Rule.
```

## GOV-HUMILITY-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-HUMILITY-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Research Humility Rule.
```

## GOV-ERROR-001

```yaml
V1_Source: registry/governance/AUDIT-RECOVERY-07_VCA_Governance_Recovery.md
V2_Destination: VCARepository_V2/00_Governance/GOV-ERROR-001.md
Owner: Governance
Stage: Governance
Status: Freeze
MigrationDecision: Migrated as governance atomic record.
Notes: Error as Foundation Audit Signal.
```

---

# Follow-up

## Missing / Deferred

```text
PGS full migration
VPB / VPOS full migration
Large benchmark migration
Client project material
Unresolved historical candidates
```

## Next Step

```text
RGA-MIG-003R-F2｜V2 Index Update
```

Reason:

The V2 index should reference the completed Wave 1 migration map and the migrated registry groups.
