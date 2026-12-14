# Architecture Decision Index

One-line index of decisions in `meta/adr/`. These records are project history; read an individual ADR only when a task touches the decision it records.

| ADR | Status | Summary |
| :--- | :--- | :--- |
| [ADR-001](./adr/ADR-001-use_adrs.md) | Accepted | Record significant architectural decisions as ADRs in `meta/adr/`. |
| [ADR-002](./adr/ADR-002-ui_framework_choice.md) | Accepted | Build the PWA frontend with Preact and Vite. |
| [ADR-003](./adr/ADR-003-scryfall_api_integration.md) | Accepted | Fetch card images from Scryfall with rate limiting, IndexedDB caching, and a descriptive User-Agent. |
| [ADR-004](./adr/ADR-004-cryptographic_shuffle.md) | Superseded by ADR-013 | Fisher-Yates shuffle backed by Web Crypto API. |
| [ADR-005](./adr/ADR-005-client_state_management.md) | Superseded by ADR-012 | JSON-in/JSON-out action-reducer game engine for library actions. |
| [ADR-006](./adr/ADR-006-deck_import_format.md) | Accepted | Semicolon-delimited native deck import/export format alongside Moxfield, Archidekt, and MTGO/Arena converters. |
| [ADR-007](./adr/ADR-007-monorepo_structure.md) | Accepted | Separate pure game logic (`@scrymat/core`) from browser UI (`@scrymat/pwa`) in an npm workspaces monorepo. |
| [ADR-008](./adr/ADR-008-typescript_and_zod.md) | Accepted | Strict TypeScript with Zod schemas at boundaries and inferred types internally. |
| [ADR-009](./adr/ADR-009-client_side_routing.md) | Superseded by ADR-015 | Client-side routing strategy for the initial SPA. |
| [ADR-010](./adr/ADR-010-local_storage_strategy.md) | Accepted | Persist saved decklists locally in `localStorage` under legacy key `scryglass:decklists`. |
| [ADR-011](./adr/ADR-011-e2e_testing_strategy.md) | Accepted | End-to-end browser testing with Playwright in CI. |
| [ADR-012](./adr/ADR-012-expand_state_engine_to_full_playmat.md) | Accepted | Expand the action-reducer engine from library-only actions to full virtual playmat zones ("Dumb Table"). |
| [ADR-013](./adr/ADR-013-deterministic_seeded_prng_for_shared_shuffling.md) | Accepted | Support deterministic seeded PRNG shuffling for shared remote decks. |
| [ADR-014](./adr/ADR-014-webrtc_data_channels_and_stateless_signaling.md) | Accepted | Peer-to-peer remote matches over WebRTC data channels using a stateless Cloudflare Worker + KV for signaling. |
| [ADR-015](./adr/ADR-015-url_based_match_routing.md) | Accepted | URL-based match routing (`/match/:roomCode`) for shareable invite links. |
