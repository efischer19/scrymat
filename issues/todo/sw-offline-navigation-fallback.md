# Serve app shell for offline service worker navigations

Opened 2026-11-29. Needs: agent
Priority: next

## Why

`packages/pwa/src/sw.ts` currently answers requests with `caches.match(request) ?? fetch(request)` for all request modes. Offline navigations to deep links (`/deck`, `/match/:code`) miss the cache and fail instead of serving the cached app shell, undermining offline-first behavior.

## Done when

- For `request.mode === 'navigate'`, the service worker falls back to the cached `/index.html` app shell when offline or when a navigation request misses cache.
- Existing offline asset caching continues to work without regressing online updates.
- Unit tests cover offline navigation fallback for deep-link paths.

## Notes

- Suggested priority: `next` (Session 2 — clean prerequisite before adding the legacy-domain SW kill-switch in `cut-over-to-scrymat-domain.md`).
- Coordinate carefully with cache-first behavior so new builds still propagate cleanly.
