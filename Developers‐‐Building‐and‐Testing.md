<!-- berrywiki
id: 019c0000-0000-7000-8000-000000000009
parent: 019c0000-0000-7000-8000-000000000007
position: 80
kind: page
tags:
  - developers
  - testing
archived: false
-->
# Building and testing

Use the repository's own entry points. `just --list` is the first map; do not
invent a universal build command for every surface.

## Fast checks

```sh
just test
just check
just lint
just formats-check
```

`just test` runs the Rust workspace tests, the parish and cutaway manifest
tests, the OTP session tests, the AffineScript/Deno tests and the SOP shell
tests. `just check` covers formatting, clippy, OTP compilation, AffineScript
type-checking and the verification contract. `just lint` adds the security
gates. `just formats-check` checks the format contracts.

## Focused checks

```sh
cargo test --locked --offline --workspace
cargo test --locked --manifest-path crates/sop-parish/Cargo.toml
cargo test --locked --manifest-path crates/sop-cutaway/Cargo.toml
tools/test-sop-shell.sh
```

For the OTP session, run the commands in `server/README.md` or the `test-otp`
recipe. For verification artefacts, use `just verify` and read
`verification/README.md` before changing a proof claim.

## Wiki

The in-repository wiki lives in `wiki/` and is checked with BerryWiki:

```sh
berrywiki check wiki
```

A proposed CI workflow for this check is recorded in
[Contributing](Developers--Contributing); it still needs a maintainer with
workflow permission to land it. Until then, run the check locally and keep the
GitHub Wiki mirror in sync by hand.