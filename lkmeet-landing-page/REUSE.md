# lkmeet-landing-page — reusability notes

**Type:** `template`

## What the consumer must change to use this elsewhere

All text content on `app/page.tsx` (e.g., 'Try LiveKit Meet for free', 'Open source video conferencing app built on...', footer links) is specific to LiveKit Meet. The `public/images/livekit-meet-home.svg` is a branded asset. The `DemoMeetingTab` and `CustomConnectionTab` components contain hardcoded UI and text. These elements will require significant customization for reuse in a different project.

## Required peer capsules

- `lkmeet-livekit-client-utils`
- `lkmeet-video-conference-core`

## Invariants you must not break

- Navigation between tabs and to meeting rooms must be functional.
- Form submissions for custom connections must correctly pass parameters.
- E2EE passphrase handling must be secure.
