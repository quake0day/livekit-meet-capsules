# lkmeet-livekit-client-utils — reusability notes

**Type:** `library`

## What the consumer must change to use this elsewhere

The `isMeetStaging()` function in `client-utils.ts` is hardcoded to check for `meet.staging.livekit.io`. This will need to be removed or parameterized for reuse in other projects. The `new Worker(new URL('livekit-client/e2ee-worker', import.meta.url))` path in `useSetupE2EE.ts` assumes a specific build setup and might need adjustment for different bundlers or project structures.

## Invariants you must not break

- E2EE passphrase encoding/decoding must be symmetrical.
- Generated room IDs must be unique and short.
- LiveKit URL construction must correctly handle different hostnames and staging environments.
