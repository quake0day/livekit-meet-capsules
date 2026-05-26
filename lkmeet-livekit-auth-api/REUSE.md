# lkmeet-livekit-auth-api — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

The `COOKIE_KEY` ('random-participant-postfix') is hardcoded and might need to be parameterized or changed for different projects. The `getCookieExpirationTime()` function sets a fixed expiration, which might need to be configurable. The `createParticipantToken` function grants broad permissions (`canPublish`, `canPublishData`, `canSubscribe`), which might need to be restricted based on application-specific roles.

## Required environment variables

- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `LIVEKIT_URL`

## Required peer capsules

- `lkmeet-livekit-client-utils`

## Invariants you must not break

- Requires valid LIVEKIT_API_KEY, LIVEKIT_API_SECRET, and LIVEKIT_URL to function.
- Generated tokens must grant appropriate video permissions for room joining, publishing, and subscribing.
- The `COOKIE_KEY` for participant postfix must remain consistent for session continuity.
