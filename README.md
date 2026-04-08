# rust-crate-patches

Pinned Rust crate snapshots used by Midwest-AI-Solutions projects when upstream
releases do not yet offer a secure, functionally equivalent dependency graph.

## Included crates

- `livekit-api 0.4.18`
- `sqlx 0.8.6`
- `sqlx-macros-core 0.8.6`

## Why this repo exists

- `livekit-api` upstream still enables `jsonwebtoken` `rust_crypto`, which pulls
  the `rsa` advisory path even though our usage only requires HS256/HMAC token
  signing and verification.
- `sqlx` and `sqlx-macros-core` upstream still expose shared
  `sqlx-mysql?/...` feature edges that keep `sqlx-mysql` in the resolved graph
  for this Postgres-only build.

These crates are mirrored from the exact snapshots already validated in the
DialDestiny backend and are intended to be consumed through Cargo
`[patch.crates-io]` git overrides pinned to a specific commit.
