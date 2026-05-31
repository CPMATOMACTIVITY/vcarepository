# GitHub / Google Sheets Source of Truth Rule

ID: GOV-SOURCE-TRUTH-01
Status: Register / not Freeze
Date: 2026-05-31
System: VCA Repository Governance

## Purpose

This rule defines the relationship between GitHub and Google Sheets in the VCA Repository workflow.

The goal is to prevent conflict, status drift, naming drift, definition drift, and silent mutation when GitHub and Google Sheets are both used.

## Core Rule

```text
GitHub = Source of Truth
Google Sheets = Read Model / Dashboard / Index
```

GitHub is the authoritative record for:

- definitions
- boundaries
- mappings
- registry entries
- RFCs
- audits
- freeze reviews
- canon decisions
- archive history
- governance history

Google Sheets is a secondary operational view for:

- index
- dashboard
- status overview
- navigation
- progress tracking
- lightweight summaries

## Conflict Rule

If GitHub and Google Sheets conflict, GitHub wins.

A Google Sheet row cannot override a GitHub record.

Any status, definition, mapping, or boundary change shown in Google Sheets is invalid unless there is a corresponding GitHub source record.

## Google Sheets Field Scope

Google Sheets should store only lightweight index fields, such as:

- ID
- Name
- System
- Category
- Status
- Version
- Summary
- Boundary Summary
- Source GitHub Path
- Source RFC
- Source Audit
- Last Updated
- Next Action

Google Sheets should not store full long-form definitions, full audits, long prompts, or canon records.

## Update Flow

Correct update flow:

```text
GitHub RFC / Audit / Registry Update
↓
GitHub Source Record
↓
Batch Sync to Google Sheets
```

Incorrect update flow:

```text
Google Sheet manual edit
↓
Treat as official registry change
```

## Manual Sheet Edit Rule

Manual Google Sheet edits may be used as notes or proposed changes only.

They do not become official until entered into GitHub through the required governance process.

## Sync Rule

Google Sheets sync should use batch update only when possible.

Avoid:

- repeated per-cell reads
- repeated metadata scans
- high-frequency API polling
- treating Sheet content as a full database

## No Silent Mutation Protection

The following must never be changed by Google Sheets alone:

- ID
- Name
- Definition
- Boundary
- Mapping
- Status
- Version
- Freeze / Canon state

All authoritative changes must be recorded in GitHub first.

## Current Status

This rule is Register-level and should be tested during the first Google Sheets sync before Freeze.
