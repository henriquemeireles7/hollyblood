---
name: hollyblood
description: 100% headless pure-Blood video editing, BYO-key AI media generation, and 3D motion graphics engine with zero UI and zero Node/React/Remotion runtime. Use for deterministic timeline edits, spec validation, Cinema 3D stills/renders, and $0 AI dry-run receipts.
---

# `hollyblood` Agent Skill

## When to Use

- Use `hollyblood` for **100% headless video editing, BYO-key AI media generation, and 3D/2D motion graphics** inside commercial apps (via [`spine`](https://github.com/henriquemeireles7/spine) or standalone packages `hollyblood.edit`, `hollyblood.motion`, `hollyblood.gen`) or via the deterministic JSON CLI and stdio MCP server (`hollyblood mcp`).
- **Zero UI, zero Node/React/Remotion runtime, zero AGPL dependencies.** Never add UI/frontend code or import `spine` or commercial apps.

## Build Once & Verify ($0, Offline)

```sh
mkdir -p .cache
blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev

# 1. Verify FFmpeg/FFprobe readiness, motion templates, and AI adapters (JSON)
.cache/hollyblood-dev doctor --json

# 2. Validate a composition spec before rendering (<10 ms, no FFmpeg required)
.cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json

# 3. Render an offline 3D PNG frame & run a $0 AI dry-run receipt
TMP_OUT="$(mktemp -d)"
.cache/hollyblood-dev film still --template liquid_splash --width 640 --height 360 --fps 24 --duration-ms 1000 --at f12 --grade agx_punchy --out "$TMP_OUT/hero.png"
.cache/hollyblood-dev gen run --modality image --provider openai --model gpt-image-1 --prompt "Matte ceramic podium" --out "$TMP_OUT/receipt.json"
rm -rf "$TMP_OUT"
```

## Core Commands & Machine Contract

| Task | Command | Notes |
|---|---|---|
| Environment & tool check | `hollyblood doctor --json` | Reports `ffmpeg_ready`, `ffmpeg_path`, `ffprobe_path`, `motion_templates`, `gen_adapters` |
| List/inspect JSON Schemas | `hollyblood schema [timeline\|timeline-v2\|composition\|storyboard\|series\|ad-kit]` | Inspect exact schema before generating specs |
| Validate spec (<10 ms) | `hollyblood validate composition --spec examples/quickstart/composition.json` | Returns RFC 6901 error pointers before invoking FFmpeg |
| Offline 3D still | `hollyblood film still --template liquid_splash --width 640 --height 360 --at f12 --out /tmp/hero.png` | Pure-Blood CPU renderer with AgX filmic grading (`--draft` for 1/2-res preview) |
| `$0` AI media dry-run | `hollyblood gen run --modality image --provider openai --model gpt-image-1 --prompt "..." --out /tmp/receipt.json` | Defaults to `--dry-run` (`spent_cents: 0`) |
| `$0` Hybrid pipeline | `hollyblood hybrid plan --prompt "..." --film-template liquid_splash --title "..."` | Strictly rejects live spend |
| Stdio MCP server | `hollyblood mcp` | Serves newline-delimited JSON-RPC on stdio |
| Shell completions | `hollyblood completions bash\|zsh\|fish` | Prints completion script from live command table (`NO_COLOR=1` strips ANSI) |

- **Integrations & Schemas:** [`docs/INTEGRATIONS.md`](../../docs/INTEGRATIONS.md) · [`schemas/doctor.schema.json`](../../schemas/doctor.schema.json) · [`schemas/composition.schema.json`](../../schemas/composition.schema.json)

- **Stdout / stderr:** Every non-MCP command emits one valid JSON document on stdout (`hollyblood <cmd> --help` emits structured JSON usage).
- **Exit codes:** `0` clean success, `1` validation/usage/runtime error, `2` completed media QA audit with findings.

## Missing-Tool Diagnostics (`ffmpeg` / `ffprobe`)

If `hollyblood doctor --json` returns `"ok":false` with `"ffmpeg_ready":false` (exit `1`), check `ffmpeg_path` / `ffprobe_path` in the JSON output:
- **macOS:** `brew install ffmpeg`
- **Ubuntu/Debian/WSL2:** `sudo apt-get update && sudo apt-get install -y ffmpeg`
- Spec inspection (`hollyblood schema`, `hollyblood validate`) and `$0` AI dry-runs (`hollyblood gen run`) still work offline without `ffmpeg`.
- Optional external backends never use hardcoded paths—configure `HOLLYBLOOD_BLOODSHOT_DIR` / `HOLLYBLOOD_BLOODSHOT` or `HOLLYBLOOD_BLOODSERVER_DIR` / `HOLLYBLOOD_BLOODSERVER` when installed outside `~/.local/bin` or `/usr/local/bin`.

## Safety & `$0` Spend Rules

1. **Mandatory `$0` dry-run default:** `hollyblood gen run` blocks live spend unless `--no-dry-run --allow-live-spend` are explicitly passed with valid spend caps and vault credentials (`HOLLYBLOOD_VAULT_PASSPHRASE`). Never pass live-spend flags in automated tests or agent runs without explicit user approval.
2. **Path & process safety:** All output/input paths reject `..` traversal, leading `-` flags, and shell metacharacters. Never bypass `bloodkit.proc.run_sandboxed`.
3. **Zero secrets in receipts/logs:** Pass all error and receipt text through `hollyblood.gen.sanitize_output`; never commit API keys or private fixtures.

## Verification Checklist Before Hand-off

```sh
blood check && blood test && clot check . --strict && clot secrets .
```
