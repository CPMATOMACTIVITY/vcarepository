# NGS｜Namespace Governance System v0.1

Status: Candidate
Type: Governance Core

## Definition

NGS is the naming and namespace governance layer for the VCA Repository.

Its responsibility is to prevent naming drift, namespace collision, and system ambiguity.

## Responsibilities

- Canonical names
- Namespace ownership
- Prefix reservation
- Alias management
- Deprecated names
- Naming migration

## Core Principle

Cases, systems, frameworks, workflows, registries, and layers must not share the same namespace role.

## Example

Correct:

IDC = Framework
Zeong = Subject

Incorrect:

ZDC = Framework + Subject mixed together

## Reserved Governance Domains

- VCA
- NGS
- IDC
- ATL
- RBL

## Outcome

NGS exists to keep repository definitions stable over time.
