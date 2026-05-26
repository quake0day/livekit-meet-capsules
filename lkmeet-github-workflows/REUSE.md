# lkmeet-github-workflows — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

The `sync-to-production.yaml` workflow uses a specific action `livekit-examples/sandbox-deploy-action@v1` and a `production_branch: 'sandbox-production'`. These are highly specific to LiveKit's internal deployment setup and will need to be replaced with project-specific deployment logic and branch names. The `test.yaml` workflow uses `pnpm` for package management, which might need to be adjusted if a different package manager is used.

## Invariants you must not break

- Test workflow must pass on all code changes.
- Deployment workflow must correctly sync to the specified production branch.
