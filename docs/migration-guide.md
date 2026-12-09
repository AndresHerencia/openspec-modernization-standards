# Migration and update guide

1. Identify the currently pinned release and inspect local changes under `openspec/schemas/amf-modernization/`.
2. Review the target release changelog and compatibility matrix.
3. Compare current schema with the target package.
4. If local modifications exist, stop and reconcile them explicitly; never overwrite silently.
5. Apply the selected release, update the exact version recorded by the project, and review the diff.
6. Run schema validation and relevant application OpenSpec checks.
7. Commit the schema/configuration update and update the Portfolio record.

## Rollback
Restore the previous schema and configuration from Git, or reinstall the exact previous release package. The application repository retains its effective schema so rollback does not depend on mutable global state.

## Customizations
Document project deviations and rationale, keep them reviewable in Git, assess whether they belong in a future standards release, and reconcile them explicitly during upgrades.
