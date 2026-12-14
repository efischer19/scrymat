# Deploy signaling worker and verify remote play end to end

Opened 2026-11-29. Needs: you
Priority: next
Blocked by: [unblock-aws-deploys](unblock-aws-deploys.md), [remote-play-client-wiring](remote-play-client-wiring.md)

## Why

`.github/workflows/deploy-signaling.yml` fails because Cloudflare credentials and KV namespaces have never been configured, and `packages/signaling/wrangler.toml` still contains placeholder KV IDs. Remote matches cannot connect until the worker is live and tested across separate networks.

## Done when

- Production and preview `SCRYMAT_SIGNALING` KV namespaces exist in Cloudflare and their IDs are committed in `packages/signaling/wrangler.toml`.
- GitHub repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` and variable `SIGNALING_URL` are configured.
- Dependabot PR bumping `cloudflare/wrangler-action` v3 → v4 is resolved and `Deploy Signaling Worker` runs green on `main`.
- Smoke test `POST`/`GET` against the deployed worker's `/api/room/:code/offer` succeeds.
- Real-device test succeeds across different networks (e.g., laptop on Wi-Fi hosting, phone on cellular joining via `/match/:code` more than 1 minute later, exchanging actions, and recovering via host resync).
- `README.md` status table and Quick Start reflect working remote play (with STUN-only NAT limitations noted).

## Notes

- Suggested priority: `next` (Session 4 — Cloudflare setup + real-device verification; ideally after `scrymat.cards` is live so CORS origins are settled).
- Check `packages/signaling/src/index.ts` for exact request/response payloads before smoke testing.
