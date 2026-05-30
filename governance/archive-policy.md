# Archive Policy

ID: GOV-ARCHIVE-01
Status: Register / not Freeze
Date: 2026-05-31
System: VCA Repository Governance

## Purpose

This policy defines how repository records should be preserved when they are no longer active, replaced, rejected, or historically superseded.

The goal is to prevent silent deletion and preserve research traceability.

## Archive Principle

Repository records should not be deleted simply because they are outdated.

Instead, they should be marked with an appropriate status and preserved with context.

## Supported Inactive Statuses

### Deprecated

Use when a record is no longer recommended for new use, but remains historically valid or informative.

### Superseded

Use when a record has been replaced by a newer version.

Required fields:

- Superseded by
- Replacement path or ID
- Reason for replacement

### Rejected

Use when a candidate, RFC, or proposal has been reviewed and should not proceed.

Required fields:

- Rejection reason
- Audit reference
- Whether future re-proposal is allowed

### Archived

Use when a record is inactive but preserved for historical reference.

Archived does not mean wrong. It means no longer active in current operation.

## Deletion Rule

Direct deletion should be avoided.

Deletion is only acceptable when:

- the file was created by mistake and contains no useful research history
- the file contains private, unsafe, or proprietary information that should not remain
- the deletion itself is recorded in an audit or governance note

## Version Preservation

When replacing a record:

```text
Old Version → Superseded / Archived
New Version → Candidate → Audit → Register / Freeze / Canon
```

Never overwrite a frozen or canon record without retaining the old version or recording the migration.

## Folder Guidance

Recommended future structure:

```text
archive/
archive/superseded/
archive/rejected/
archive/deprecated/
```

This folder structure is recommended but not required until the repository grows larger.

## Relationship to No Silent Mutation

This policy supports the No Silent Mutation rule.

A record may become inactive, but its history must remain visible unless there is a clear safety, privacy, or proprietary reason to remove it.

## Current Status

This policy is Register-level. It should be tested through actual archive cases before Freeze.
