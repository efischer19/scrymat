# Post-rename housekeeping and repo cleanup

Opened 2026-11-29. Needs: either
Priority: later

## Why

Several minor leftovers remain from the `scryglass` → `scrymat` rename and the earlier Copilot-driven development wave: user-facing deck format labels still say "scryglass", `mkdocs.yml` and `docs-src/index.md` have stale URLs/notes, GitHub Pages serves a stale page with no deploy workflow, and ~100 merged `copilot/*` branches linger on `origin`.

## Done when

- User-facing deck format labels in `packages/pwa` (`DeckInput.tsx`, `ExportDropdown.tsx`, exported filename) use "Scrymat" while still accepting legacy `scryglass` imports and leaving browser storage keys untouched (with comments noting they are intentionally legacy).
- `mkdocs.yml` and `docs-src/index.md` no longer have stale `scryglass` repo/package claims, and GitHub Pages is either wired to a build workflow or disabled.
- Merged `copilot/*` and old patch branches on `origin` are pruned (with owner approval) and GitHub's "Automatically delete head branches" setting is enabled.
- Open PRs (`#214` status update) and superseded `docs/reset-to-useful-plan` branch are reconciled cleanly.

## Notes

- Suggested priority: `later` (pick off any time once deploys and remote play are working).
- Never rename `scryglass:decklists`, `scryglass-theme`, `scryglass-image-cache`, or `scryglass-shell-*` storage keys.
