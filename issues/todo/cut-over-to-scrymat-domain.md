# Cut over live site to scrymat.cards with clean redirect

Opened 2026-11-29. Needs: you
Priority: next
Blocked by: [unblock-aws-deploys](unblock-aws-deploys.md), [sw-offline-navigation-fallback](sw-offline-navigation-fallback.md)

## Why

`scrymat.cards` is registered and delegated to Route 53, but has no DNS records or CloudFront alias yet. Visitors still land on `scryglass.cards`. Because the PWA's service worker is cache-first, a naive redirect of `/sw.js` would strand returning installs on an old cached app.

## Done when

- Route 53 hosted zone for `scrymat.cards` matches registrar delegation and has A/AAAA alias records for apex and `www` pointing to CloudFront.
- A DNS-validated ACM certificate in `us-east-1` covers `scrymat.cards`, `www.scrymat.cards`, and `scryglass.cards` (plus `www.scryglass.cards` if aliased) and is attached to the CloudFront distribution.
- `https://scrymat.cards/` and `https://scrymat.cards/match/TEST01` return HTTP 200 with a valid certificate.
- After `scrymat.cards` is live, a kill-switch branch in `packages/pwa/src/sw.ts` unregisters itself, clears caches, and navigates open tabs on `scryglass.cards` to `https://scrymat.cards<pathname>` (with unit test).
- A CloudFront Function 301-redirects `scryglass.cards` (except `/sw.js`) and `www.scrymat.cards` to `https://scrymat.cards`.
- `README.md`, `docs-src/deployment.md`, and the GitHub repo homepage point to `https://scrymat.cards`.

## Notes

- Suggested priority: `next` (Session 3 — AWS + small kill-switch PR).
- **Important ordering:** Do NOT merge the `sw.ts` legacy-domain kill-switch until `https://scrymat.cards` is verified live.
- Export any decks saved on `scryglass.cards` before enabling the redirect (`localStorage` is per-origin). Keep legacy storage key names unchanged.
