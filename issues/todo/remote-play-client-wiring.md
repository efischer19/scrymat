# Wire remote play client for cross-network matches

Opened 2026-11-29. Needs: agent
Priority: now

## Why

WebRTC remote play and the Cloudflare signaling worker are implemented and unit-tested, but three client/worker gaps prevent real cross-network play once deployed:

1. `DEFAULT_SIGNALING_BASE_URL` is hardcoded to same-origin `/api/room`, which hits S3/CloudFront instead of the signaling worker.
2. `new RTCPeerConnection()` passes no ICE servers, so connections only work on the same machine or LAN.
3. The host's answer poll timeout (`DEFAULT_POLL_TIMEOUT_MS = 30_000`) is too short for sharing a room code over text, while the worker keeps rooms for 300 s.

## Done when

- `packages/pwa` reads `import.meta.env.VITE_SIGNALING_URL` (typed in `vite-env.d.ts`, falling back to `/api/room` in dev) and passes it to `WebRtcDataChannelManager`.
- `.github/workflows/deploy-aws.yml` passes `VITE_SIGNALING_URL: ${{ vars.SIGNALING_URL }}` during the PWA build step.
- `WebRtcDataChannelManager` configures public STUN servers by default (`stun:stun.cloudflare.com:3478`, `stun:stun.l.google.com:19302`) and accepts an `iceServers` override.
- Host answer polling waits roughly the worker TTL (~5 min) while showing a waiting state instead of timing out at 30 s; guest offer polling remains short.
- Signaling worker CORS can be restricted to the deployed site origins plus localhost dev, and `docs-src/deployment.md` documents the signaling worker setup.
- Unit tests cover configured signaling URL, ICE server config, and extended host wait behavior.

## Notes

- Suggested priority: `now` (Session 2 — pure repo code PR, unblocked by Cloudflare setup and safe to merge before the worker is deployed).
- Keep TURN out of scope for now; document the STUN-only limitation for strict/symmetric NATs.
- Commit-reveal and seeded PRNG wiring into remote sync are intentionally deferred.
