# lkmeet-video-conference-core — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

The `CONN_DETAILS_ENDPOINT` is hardcoded to `/api/connection-details`. This will need to be updated if the API route changes in a different project. The `alert` messages for `DeviceUnsupportedError` and other errors are hardcoded and might need to be customized or replaced with a more generic notification system. The default `videoCodec` 'vp9' is hardcoded in `PageClientImpl.tsx`.

## Required environment variables

- `NEXT_PUBLIC_CONN_DETAILS_ENDPOINT`
- `NEXT_PUBLIC_SHOW_SETTINGS_MENU`

## Required peer capsules

- `lkmeet-livekit-client-utils`
- `lkmeet-livekit-ui-components`

## Invariants you must not break

- Room connection must be stable and handle disconnections gracefully.
- E2EE setup must correctly initialize the worker and key provider.
- Video and audio tracks must be enabled based on user choices.
- Error messages must be user-friendly and actionable.
