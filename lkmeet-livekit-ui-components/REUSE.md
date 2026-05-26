# lkmeet-livekit-ui-components — reusability notes

**Type:** `library`

## What the consumer must change to use this elsewhere

The `BACKGROUND_IMAGES` array in `CameraSettings.tsx` contains hardcoded paths to specific background images (`public/background-images/`). These will need to be replaced or parameterized. The `toast` styling in `RecordingIndicator.tsx` is specific to the `lk-button` class and colors. The Datadog integration in `Debug.tsx` (using `NEXT_PUBLIC_DATADOG_CLIENT_TOKEN` and `NEXT_PUBLIC_DATADOG_SITE`) is specific and should be removed or made optional. Keyboard shortcuts (Cmd/Ctrl-Shift-A, Cmd/Ctrl-Shift-V) are hardcoded.

## Required environment variables

- `NEXT_PUBLIC_SHOW_SETTINGS_MENU`
- `NEXT_PUBLIC_LK_RECORD_ENDPOINT`
- `NEXT_PUBLIC_DATADOG_CLIENT_TOKEN`
- `NEXT_PUBLIC_DATADOG_SITE`

## Required peer capsules

- `lkmeet-livekit-client-utils`

## Invariants you must not break

- Keyboard shortcuts must not conflict with browser or OS shortcuts.
- Media device menus must correctly list available devices.
- Recording indicator must accurately reflect the room's recording status.
