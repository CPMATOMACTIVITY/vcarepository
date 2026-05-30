# Freeze

Working baseline records that should be preserved across future sessions and updates.

Freeze means the item is stable enough to use as a reference baseline, but it is not automatically Canon. Future changes require versioned revision rather than silent mutation.

## Entry Format

```md
## FRZ-YYYYMMDD-XXX｜Title

- Status: Freeze
- Date:
- Related System:
- Frozen Definition:
- Boundary:
- Governance Note:
- Evidence / Context:
- Revision Rule:
```

## Entries

## FRZ-20260531-001｜GitHub VCA Repository Initialization Baseline

- Status: Freeze
- Date: 2026-05-31
- Related System: VCA Repository / Governance / Registry Infrastructure
- Frozen Definition: `CPMATOMACTIVITY/vcarepository` is the external private GitHub repository for storing VCA-related structured research records, governance definitions, and versioned registry entries.
- Boundary: This freeze covers repository initialization, readable/writable GitHub connection, and minimal folder/file skeleton only. It does not canonize any VCA, VPB, PGS, VCL, or VCAVS theory content.
- Governance Note: Repository entries should use versioned updates. Existing Freeze or Canon definitions must not be silently mutated.
- Evidence / Context: Repository was confirmed readable and writable; `README.md`, `registry/register.md`, `registry/freeze.md`, `registry/canon.md`, `governance/status-definition.md`, `governance/update-rules.md`, and `systems/README.md` were created and file-level read tests succeeded.
- Revision Rule: Future structural changes should be added as new freeze/revision entries or explicit governance updates, not by silently rewriting this baseline.
