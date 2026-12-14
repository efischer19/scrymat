# Fix local PWA tests on Node 25+ and move CI off EOL Node 20

Opened 2026-11-29. Needs: agent
Priority: now

## Why

On Node 25+, Node's built-in experimental `localStorage` global shadows jsdom's in Vitest, causing ~86 `@scrymat/pwa` tests to fail locally (`TypeError: Cannot read properties of undefined (reading 'clear')`). Meanwhile, GitHub Actions workflows (`ci.yml`, `deploy-aws.yml`, `deploy-signaling.yml`) are still pinned to Node 20 (EOL April 2026), and `e2e-tests` fails on `ubuntu-latest` (now `ubuntu-26.04`) because Playwright 1.59.1 does not support `ubuntu26.04-x64`.

## Done when

- `npm test` passes cleanly from repo root on Node 25/26 as well as Node 22 (fix via Vitest setup / `--no-experimental-webstorage` or equivalent).
- A root `.nvmrc` pins Node 22 (and `engines.node` in root `package.json` matches).
- All GitHub Actions workflows use `node-version-file: '.nvmrc'` instead of hardcoded `'20'`.
- `e2e-tests` passes in CI (either upgrade `@playwright/test` to a version supporting Ubuntu 26.04 or pin `runs-on: ubuntu-24.04`), unblocking Dependabot PR `#215`.
- CI (unit, Playwright E2E, Lighthouse) is green and the temporary Node 25+ workaround note is removed from `AGENTS.md`.

## Notes

- Suggested priority: `now` (Session 1 or 2 — restores green local `npm test` without flags).
- Verify both unit tests and `npm run build` / `npm run lint` under Node 22 and Node 26.
