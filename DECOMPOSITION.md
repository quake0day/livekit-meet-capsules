# Decomposition

**Source:** `https://github.com/livekit-examples/meet`

**Plan summary.** This repository, `livekit-examples/meet`, is a Next.js application demonstrating a video conferencing solution built with LiveKit. The decomposition aims to extract reusable components, APIs, and utilities related to LiveKit integration, UI, and backend services, while isolating project-specific configurations and branding into templates or dedicated capsules.

## Capsules produced (11)

- [`lkmeet-livekit-auth-api`](lkmeet-livekit-auth-api/) — see [REUSE.md](lkmeet-livekit-auth-api/REUSE.md)
- [`lkmeet-livekit-recording-api`](lkmeet-livekit-recording-api/) — see [REUSE.md](lkmeet-livekit-recording-api/REUSE.md)
- [`lkmeet-livekit-client-utils`](lkmeet-livekit-client-utils/) — see [REUSE.md](lkmeet-livekit-client-utils/REUSE.md)
- [`lkmeet-livekit-ui-components`](lkmeet-livekit-ui-components/) — see [REUSE.md](lkmeet-livekit-ui-components/REUSE.md)
- [`lkmeet-video-conference-core`](lkmeet-video-conference-core/) — see [REUSE.md](lkmeet-video-conference-core/REUSE.md)
- [`lkmeet-nextjs-app-shell`](lkmeet-nextjs-app-shell/) — see [REUSE.md](lkmeet-nextjs-app-shell/REUSE.md)
- [`lkmeet-landing-page`](lkmeet-landing-page/) — see [REUSE.md](lkmeet-landing-page/REUSE.md)
- [`lkmeet-build-config`](lkmeet-build-config/) — see [REUSE.md](lkmeet-build-config/REUSE.md)
- [`lkmeet-github-assets`](lkmeet-github-assets/) — see [REUSE.md](lkmeet-github-assets/REUSE.md)
- [`lkmeet-github-workflows`](lkmeet-github-workflows/) — see [REUSE.md](lkmeet-github-workflows/REUSE.md)
- [`lkmeet-public-background-images`](lkmeet-public-background-images/) — see [REUSE.md](lkmeet-public-background-images/REUSE.md)

## Leftover files: 3

The `README.md` and `LICENSE` files are specific to the original repository's documentation and licensing, respectively, and are not reusable components. The `.gitattributes` file contains Git LFS configuration specific to how this repository manages large files, which is not a reusable software capsule.

## Next steps

```bash
# Validate every produced capsule
capsule validate .

# Reconstruct the whole composition into a runnable site
capsule reconstruct --from . --out ./out
```
