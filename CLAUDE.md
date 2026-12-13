# CLAUDE.md

Read `AGENTS.md` first — it is the primary instruction file for this
repository. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Preferred verification routes named in `flake.nix`: `nix flake
  check` (the package build, whose check phase runs the test suite
  where `doCheck` is set) and Cargo as the fast dev loop on the host.
- No `.claude/skills/` directory or `.agents/memory/` directory is
  shown in this repo's root listing; do not assume either exists.
