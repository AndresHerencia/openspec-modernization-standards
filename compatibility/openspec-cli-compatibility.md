# OpenSpec CLI compatibility

Compatibility statements are based on recorded execution evidence. Structural validation, artifact workflow checks and human acceptance are separate outcomes.

## APP-000 pilot

| Standards package | OpenSpec CLI | Project-local schema resolution | Artifact workflow evidence | Strict change validation | Status |
|---|---:|---|---|---|---|
| Current draft (APP-000 pilot) | 2.3.0 | PASS | PASS — proposal, design and tasks instructions resolved; artifacts present; specs explicitly skipped for this tooling-only change | PASS — valid=true, zero failures, exit code 0 | Technical pilot validated; human acceptance completed 2026-12-09 |

Evidence is recorded in the Modernization Portfolio at:

`applications/APP-000-hello-world-java/openspec/changes/archive/2026-12-09-amf-standard-validation/tasks.md`

The recorded evidence establishes:
- OpenSpec CLI version 2.3.0.
- Project configuration selects amf-modernization; change-level skip_specs: true is present.
- OpenSpec status reports proposal, design and tasks as done, and specs as skipped.
- Artifact instructions resolve against amf-modernization; tasks retains its declared dependencies on specs and design, with the specs dependency satisfied through the supported skipped state.
- openspec show reports zero deltas, and the change has no specs directory.
- Strict validation of the change reports valid, zero failures and exit code 0; the informational skip-specs notice is expected.
- The change received formal human approval on 2026-12-09 and was archived through OpenSpec; the archived record is published in the Modernization Portfolio.

This evidence validates the recorded APP-000 project-local schema and change workflow. It does not claim a separate clean-room generation/update test, nor does it constitute stable-release approval.

## Validation protocol for future CLI or schema versions

1. Record exact CLI version and environment.
2. Run `openspec schema validate amf-modernization`.
3. Run `openspec schema which amf-modernization`; confirm project-level resolution.
4. Create a controlled change and generate applicable artifacts.
5. Update an existing artifact and verify schema guidance.
6. Run native change validation and inspect artifacts.
7. Record command output, limitations and outcome in the application's system of record.

Schema validation proves structural validity only. It does not prove semantic quality, functional correctness or human approval.
