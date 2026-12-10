# OpenSpec Modernization Standards

Versioned OpenSpec schemas and engineering standards for application modernization.

> **Status: draft — APP-000 technical pilot validated and formally accepted; stable release pending.** The APP-000 pilot was validated with OpenSpec CLI 2.3.0, reviewed and formally accepted on 2026-12-09, and archived in the Modernization Portfolio. This repository remains a draft until a separately reviewed stable standards release is published.

## Scope

This repository is the source of truth for the `amf-modernization` schema, normative rules for OpenSpec artifacts, compatibility information, and adoption/release guidance.

It does not contain AMF agents, skills, prompts, installer code, application source code, or project-specific OpenSpec changes.

## Responsibilities

| Asset | Responsibility |
|---|---|
| OpenSpec | Change lifecycle, artifact workflow and schema-driven validation |
| This repository | Master copy of versioned modernization standards and schema |
| AMF | Reusable agents/skills and guided adoption; future distribution automation |
| Application repository | Pinned effective schema under `openspec/schemas/amf-modernization/` and project configuration |
| Modernization Portfolio | Records the exact standards version adopted by each application |

OpenSpec remains the single source of truth for each change. Do not create parallel plans, duplicate Definition of Done documents, or evidence checklists.

## Structure

- `schemas/amf-modernization/`: distributable schema and templates.
- `standards/`: normative rule catalog.
- `compatibility/`: tested OpenSpec CLI compatibility.
- `docs/`: adoption, versioning and migration.
- `.github/workflows/`: repository validation automation (to be added after the pilot establishes the supported validation commands).

## Baseline

- Normative source: MF-10 catalog v0.2 (41 rules: 8 transversal, 8 proposal, 9 specs, 8 design, 8 tasks).
- Workflow: derived from OpenSpec `spec-driven`; preserve artifact IDs, paths, dependencies and lifecycle.
- Pilot: APP-000 (Hello World Java).
- OpenSpec CLI observed in the pilot: 2.3.0. Repository-level compatibility reproduction is pending.
- No stable release has been published.

## Validation

From an application repository with OpenSpec CLI installed:

```bash
openspec schema validate amf-modernization
openspec schema which amf-modernization
```

Structural validation does not establish semantic quality or human approval; those are assessed through review and the APP-000 pilot.

See [adoption](docs/adoption.md), [versioning](docs/versioning.md), [migration](docs/migration-guide.md), [compatibility](compatibility/openspec-cli-compatibility.md) and the [rule catalog](standards/rule-catalog.md).
