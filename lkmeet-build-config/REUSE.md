# lkmeet-build-config — reusability notes

**Type:** `adapter`

## What the consumer must change to use this elsewhere

The `package.json` contains specific dependency versions and `pnpm` as the package manager, which might need adjustment. The `.env.example` lists specific LiveKit and S3 environment variables. `next.config.js` includes `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers, which may or may not be required for other projects. `renovate.json` is specific to dependency update automation.

## Invariants you must not break

- All build and linting scripts must be functional.
- TypeScript compilation must succeed without errors.
- Dependencies must be correctly specified and resolvable.
