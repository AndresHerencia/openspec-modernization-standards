# Versioning and releases

The standards package follows Semantic Versioning independently of AMF and OpenSpec CLI versions.

- **MAJOR**: incompatible normative rule, artifact structure, schema workflow or consumer contract change.
- **MINOR**: backward-compatible rule or capability addition.
- **PATCH**: compatible correction, clarification or editorial/template fix that does not change the standard's contract.

Every stable release includes an immutable `vX.Y.Z` tag, distributable schema package, SHA-256 checksum, changelog entry, tested OpenSpec CLI compatibility and successful schema/pilot evidence.

Do not publish a stable release until the APP-000 MF-12 technical pilot is validated, its evidence is recorded, and formal human review/acceptance is complete. The technical pilot has been executed with OpenSpec CLI 2.3.0; human acceptance remains a separate release gate. Applications consume an exact version and Portfolio records that version; no application may track a floating reference.

The `version: 1` field in `schema.yaml` is OpenSpec's schema-definition format version, not this package's SemVer.
