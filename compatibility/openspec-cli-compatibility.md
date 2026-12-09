# OpenSpec CLI compatibility

Compatibility is recorded only after executing schema validation and the pilot workflow with the stated CLI version.

| Standards package | OpenSpec CLI | Schema validation | Generation/update pilot | Status |
|---|---:|---|---|---|
| Unreleased draft | 2.3.0 | Earlier APP-000 lab fork validated; repository copy pending reproduction | Pending MF-12 | Not certified |

## Validation protocol
1. Record exact CLI version and environment.
2. Run `openspec schema validate amf-modernization`.
3. Run `openspec schema which amf-modernization`; confirm project-level resolution.
4. Create a controlled change and generate applicable artifacts.
5. Update an existing artifact and verify schema guidance.
6. Run native change validation and inspect artifacts.
7. Record command output, limitations and outcome.

Schema validation proves structural validity only. It does not prove semantic quality, functional correctness or human approval.
