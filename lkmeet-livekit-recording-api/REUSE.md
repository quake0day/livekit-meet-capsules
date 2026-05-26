# lkmeet-livekit-recording-api — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

The recording endpoints explicitly state: 'DO NOT USE THIS FOR PRODUCTION PURPOSES AS IS' due to a lack of user authentication. This is a critical point for reuse. The S3 configuration (endpoint, region, bucket) and the `filepath` format for recordings (`${new Date(Date.now()).toISOString()}-${roomName}.mp4`) are hardcoded and will need to be parameterized. The `layout: 'speaker'` for `startRoomCompositeEgress` is also hardcoded.

## Required environment variables

- `LIVEKIT_API_KEY`
- `LIVEKIT_API_SECRET`
- `LIVEKIT_URL`
- `S3_KEY_ID`
- `S3_KEY_SECRET`
- `S3_BUCKET`
- `S3_ENDPOINT`
- `S3_REGION`

## Invariants you must not break

- Requires valid LiveKit and S3 credentials to operate.
- Recording cannot start if a recording is already active for the room.
- Recording stops all active egresses for a given room.
