# lkmeet-nextjs-app-shell — reusability notes

**Type:** `template`

## What the consumer must change to use this elsewhere

The `metadata` object in `app/layout.tsx` (title, description, twitter, openGraph, icons) is highly specific to 'LiveKit Meet' branding and URLs (`meet.livekit.io`). The `themeColor` is also specific. All these values will need to be customized for any new project. The `globals.css` contains project-specific styling for headers and footers.

## Invariants you must not break

- All required metadata fields (title, description, etc.) must be present.
- Global styles must not interfere with component-specific styles.
