# Unblock AWS deploys and SPA deep links

Opened 2026-11-29. Needs: you
Priority: now

## Why

Every `Deploy to AWS` run on `main` has failed since the `scryglass` → `scrymat` repo rename with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. As a result, `scryglass.cards` still serves an outdated Scryglass build and returns HTTP 403 on every deep link (`/deck`, `/match/:code`).

## Done when

- The AWS IAM deploy role's OIDC trust policy accepts this repo's immutable GitHub OIDC subject (`sub` claim) for `refs/heads/main` (check current customization via `gh api repos/<owner>/<repo>/actions/oidc/customization/sub`).
- The CloudFront distribution maps 403 and 404 errors to `/index.html` with HTTP 200 (short error caching TTL).
- `Deploy to AWS` runs green on `main`, `https://scryglass.cards` serves the current Scrymat build (`<title>Scrymat</title>`), and `/match/TEST01` returns HTTP 200.
- `docs-src/deployment.md` documents the immutable OIDC subject format and CloudFront SPA error responses, and `README.md` status reflects live `main`.

## Notes

- Suggested priority: `now` (Session 1 — prerequisite for domain cutover and verifying remote play).
- Snapshot the current IAM trust policy and CloudFront distribution config before applying changes so rollback is trivial.
- Keeping legacy AWS resource names (`scryglass-*`) is fine; renaming infrastructure is out of scope.
