# CLAUDE.md — ghayma_auth (Ghayma-Dart-SDK)

> **Source of truth — Ghayma-Architect.** Auth behaviour is specified in the Ghayma-Architect repo (`auth-service/`, `surfaces/sdks.md`; sibling folder `Ghayma-Architect/` in the operator's workspace). Read it before changing behaviour, and say in the PR body whether it was updated or did not need it.

## What this is

`ghayma_auth`: the Dart and Flutter client of the Ghayma **auth service** (`https://auth.ghayma.tech`): sign-in, sessions, 2FA, PKCE OAuth, native Google sign-in. Auth only: no storage, database or project-key API. It mirrors the browser client of the TypeScript SDK (`@ghayma/sdk/client`, repo `Ghayma-SDK`), which is the reference when behaviour is unclear.

Published on pub.dev. **The repo is public**: nothing internal goes into code, comments, tests or PRs.

## Rules that always apply

- Customers' apps depend on this. A change to a request, a model or a default is a breaking change until proven otherwise. For anything beyond a small fix: discovery → plan → the maintainer's approval → phased commits.
- Work in a worktree cut from a fresh `origin/main`, one session per worktree. One PR for the change; the maintainer merges. Never push to `main`, never merge.
- **Never push a `v*` tag.** A tag matching `vX.Y.Z` publishes to pub.dev (`publish.yml`, pub.dev automated publishing), and a published version cannot be taken back. The maintainer cuts releases: bump `pubspec.yaml` and `CHANGELOG.md` only when asked.
- No `Co-Authored-By` or AI attribution in commits, PRs or repo content. No real key or token in an example or a test.

## Commands

```bash
dart pub get
dart format --output=none --set-exit-if-changed .
dart analyze --fatal-infos        # lints/recommended + strict-casts, strict-inference, strict-raw-types
dart test                         # unit tests; the conformance tag is skipped
tool/conformance.sh               # conformance tests against a Prism mock of the spec (needs Node and npx)
tool/sync_spec.sh                 # refresh spec/auth.v1.yaml from the live openapi.yaml
```

CI (GitHub-hosted): job `test` runs format, analyze, test and then **the spec freshness check** (`tool/sync_spec.sh` followed by `git diff --exit-code spec/`); job `conformance` runs `tool/conformance.sh`.

**CI goes red when the live auth contract changes**, even on a PR that touched nothing related: the vendored `spec/auth.v1.yaml` no longer matches `auth.ghayma.tech/openapi.yaml`. The fix is to sync the spec, read the diff, and adapt the client and tests to it in the same PR.

## Layout

| Path | What |
|---|---|
| `lib/ghayma_auth.dart` | The public exports: `GhaymaAuth`, `GhaymaAuthException`, `TwoFactorRequiredException`, the models, `Pkce`, `TokenStorage` / `InMemoryTokenStorage` |
| `lib/src/client.dart` | `GhaymaAuth`: the flows, refresh scheduling |
| `lib/src/http.dart` | The HTTP layer: `{baseUrl}/v1/{appSlug}{path}`, headers, timeout, error mapping |
| `lib/src/session.dart` | `TokenStorage`: the session store an app supplies |
| `lib/src/models/` | Response models |
| `spec/auth.v1.yaml` | The vendored OpenAPI contract of the auth service |
| `test/unit/` | Unit tests on `package:http/testing` mocks; `spec_examples.dart` loads named examples from the spec |
| `test/conformance/` | Tagged `conformance`; skipped by `dart_test.yaml` unless run through `tool/conformance.sh` |
| `docs/` | Dated plans, excluded from the package by `.pubignore` |

## Behaviour to preserve

- **Nothing is read from the environment** in `lib/`: `serverKey` and `baseUrl` are explicit arguments.
- **A server key is for servers.** `X-Ghayma-Server-Key` and `X-Ghayma-Client-IP` are sent together or not at all, and only when the address passes the IP-literal check. It never ships inside a Flutter app.
- **Sessions are in memory by default.** A Flutter app persists them by passing its own `TokenStorage` (secure storage); the package picks no storage plugin.
- **Refresh**: scheduled 60 s before expiry, a token within 30 s of expiry counts as stale, and concurrent refreshes share one in-flight rotation. HTTP timeout 30 s.
- The OAuth sign-in methods throw `TwoFactorRequiredException` when the app's 2FA policy applies: no session was created, and its `result` says how to finish (verify, or enrol). It is a step of the flow, not a failure.
