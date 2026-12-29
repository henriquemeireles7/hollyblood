# Agent Contract (`hollyblood`)

Instructions for coding agents working in this repository. Load [`skills/hollyblood/SKILL.md`](skills/hollyblood/SKILL.md) for the full agent playbook, and see [CONTRIBUTING.md](CONTRIBUTING.md) for human PR workflow.

## Build & Verify Commands

Toolchain: Blood version pinned in [`blood-toolchain.toml`](blood-toolchain.toml) + Clang 16+ + `ffmpeg`/`ffprobe`.

```sh
blood check && blood test
blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev
.cache/hollyblood-dev doctor --json
clot check . --strict && clot secrets .
```

## Non-Negotiable Invariants

1. **100% headless Layer 2 library (`Apache-2.0`).** Zero UI/frontend code, zero Node/React/Remotion runtime, zero AGPL dependencies, and zero imports from `spine` or commercial apps. Preserve third-party MIT notices in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
2. **Pure zero-I/O core.** `hollyblood.core` must stay `caps: []`.
3. **JSON, MCP & exit-code contract.** Every CLI command prints one JSON document on stdout (`hollyblood mcp` speaks newline-delimited JSON-RPC on stdio). Exit `0` clean, `1` validation/usage/runtime error, `2` completed media QA audit with findings.
4. **Sandboxed processes & portable paths.** Run `ffmpeg`/`ffprobe`/`bloodshot`/`bloodserver` strictly through `bloodkit.proc.run_sandboxed`; reject `..` traversal, leading-dash outputs, and metachars. Never hardcode personal paths—use `HOLLYBLOOD_BLOODSHOT*` / `HOLLYBLOOD_BLOODSERVER*` env vars or `$HOME`.
5. **`$0` spend & zero-secret rule.** `gen run` and `hybrid` default to `--dry-run` (`spent_cents: 0`); never log, echo, or commit API keys or raw credentials (`hollyblood.gen.sanitize_output` on all errors/receipts).

## Commits & Pull Requests

- Use Conventional Commits (`feat:`, `fix:`, `perf:`, `refactor:`, `docs:`, `test:`, `chore:`).
- Add a deterministic offline regression test for every bug fix before opening a fork PR.
