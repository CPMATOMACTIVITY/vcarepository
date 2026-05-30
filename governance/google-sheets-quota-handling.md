# Google Sheets Quota Handling Rule

ID: GOV-SHEET-QUOTA-01
Status: FREEZE baseline
Date: 2026-05-31
System: VCA Repository

## Definition

Google Sheets is not the primary source of truth for the VCA Repository.

Google Sheets is used as:

- Index
- Dashboard
- Status Table
- Navigation Layer

GitHub is used as:

- Primary Record
- Versioned Source of Truth
- Registry File Storage
- Governance History

## Quota Context

Observed failure mode:

```text
429 Too Many Requests
```

Operational implication:

High-frequency spreadsheet reads can interrupt repository work. Spreadsheet usage must therefore be optimized for low-read, batch-write workflows.

## Frozen Workflow

### 1. GitHub First

All formal Registry / Governance / Freeze / Canon content should be written to GitHub first, then synchronized to Google Sheets as index rows.

### 2. Spreadsheet Is Not a Full Text Library

Spreadsheet entries should store summaries and pointers, not long-form registry text.

Recommended spreadsheet fields:

- ID
- Name
- System
- Category
- Status
- Version
- Definition Summary
- Boundary Summary
- Dependencies
- Source / Evidence
- Audit Date
- Last Updated
- Doc Link
- Risk / Notes
- Next Action

### 3. Avoid High-Frequency Reads

Avoid:

- repeated metadata scans
- repeated range checks
- per-cell reads
- repeated reads across many tabs

### 4. Batch Sync

When syncing to Google Sheets, prefer:

- minimal reads
- batch updates
- multi-row writes
- spreadsheet as operational index only

## Governance Rule

A Google Sheets quota error does not invalidate GitHub registry records.

GitHub remains the authoritative repository record.

Google Sheets is a secondary operational index.
