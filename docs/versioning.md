# Versioning and releases

The standards package follows Semantic Versioning independently of AMF and OpenSpec CLI versions.

- **MAJOR**: incompatible normative rule, artifact structure, schema workflow or consumer contract change.
- **MINOR**: backward-compatible rule or capability addition.
- **PATCH**: compatible correction, clarification or editorial/template fix that does not change the standard's contract.

Every stable release includes an immutable `vX.Y.Z` tag, distributable schema package, SHA-256 checksum, changelog entry, tested OpenSpec CLI compatibility and successful schema/pilot evidence.

The APP-000 MF-12 technical pilot has been validated with OpenSpec CLI 2.3.0, its evidence is recorded in the Modernization Portfolio, and formal human review/acceptance was completed on 2026-12-09. The accepted change was archived and published in the Portfolio. These steps satisfy the APP-000 pilot and human-acceptance gates; they do not by themselves authorize a stable release.

Before publishing a stable release, complete the remaining release preparation and review: verify the distributable package and checksum, changelog, release metadata, and supported CLI compatibility evidence. Applications consume an exact version and Portfolio records that version; no application may track a floating reference.

The `version: 1` field in `schema.yaml` is OpenSpec's schema-definition format version, not this package's SemVer.
