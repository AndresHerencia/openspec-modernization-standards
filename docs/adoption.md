# Adoption guide

Vendor the selected schema locally in each application repository so the effective standard is explicit, reviewable and reproducible.

1. Select an exact published standards release.
2. Download its schema package and verify the published SHA-256 checksum.
3. Copy package contents into `openspec/schemas/amf-modernization/`.
4. Set `openspec/config.yaml` to:

```yaml
schema: amf-modernization
```

5. Commit the schema and configuration with the application.
6. Record the exact standards release in the application's Portfolio record.

Never depend on `main`, `latest` or a floating reference.

## Responsibilities
- Schema instructions contain normative rules, conditions and constraints. Every modernization change requires proposal.md and design.md; design depth is proportional to complexity and must explicitly state when no relevant architectural impact is identified.
- Templates provide structure and authoring prompts; they do not duplicate the full rule catalog.
- OpenSpec validation checks structural constraints supported by the tool. Use skip_specs: true only when no spec-level behavior or contract changes; this skips the specs artifact but does not remove the declared tasks dependencies on specs and design.
- Human review evaluates semantics, architecture, risk, exceptions and approval gates.
- Evidence remains in its system of record (commit, PR, CI, test report, deployment system); reference it where useful rather than copying it into artifacts.

Verify locally with `openspec schema validate amf-modernization` and `openspec schema which amf-modernization`. The project-level schema should resolve from `openspec/schemas/`.
