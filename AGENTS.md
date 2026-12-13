# AGENTS.md

## What this repo is

Assay is the fleet MCP conformance test kit, per `flake.nix` and
`Cargo.toml`. It is a Rust package (`assay`, version 0.2.0, edition
2021, `publish = false`).

## Layout

- `src/` — the Rust source.
- `tests/` — the test suite.
- `Cargo.toml` / `Cargo.lock` — package manifest and lockfile.
  Dependencies shown: `libc`, `serde_json`, `thiserror`, and
  `tiktoken-rs` pinned at `=0.7.0`.
- `CHANGELOG.md` — change history.
- `flake.nix` / `flake.lock` — reproducible Nix build.

## Build / test (from flake.nix)

- `nix build` — sandboxed package build (crane; no network at build
  time, all inputs pinned in `flake.lock`).
- `nix flake check` — the package build; its check phase runs the
  test suite where `doCheck` is set.
- `nix develop` — dev shell with the pinned toolchain and the native
  inputs the build needs.
- Cargo remains the fast dev loop on the host, per `flake.nix`.
  Nixpkgs and crane are pinned to the same revisions across the
  estate so builds are comparable repo to repo.

## Conventions

- No README, `.agents/memory/`, or skills directory is shown in this
  repo's root listing; check before assuming any of them exists, and
  do not invent behaviour beyond what `src/`, `tests/`, and
  `CHANGELOG.md` show.
