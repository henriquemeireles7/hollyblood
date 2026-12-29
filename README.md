<!-- standalone-oss-split: henriquemeireles7/hollyblood (Apache-2.0) from getzenyOS -->
<div align="center">

<img src="assets/hollyblood-logo.svg" alt="hollyblood" width="260">

<p><strong>100% headless video editing, BYO-key AI media generation, and 3D motion graphics engine in pure Blood — zero UI, zero Node/React/Remotion runtime.</strong></p>

<p>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-18191b"></a>
  <a href="blood-toolchain.toml"><img alt="Blood 0.0.23" src="https://img.shields.io/badge/Blood-0.0.23-dc1f3a"></a>
  <img alt="Layer 2" src="https://img.shields.io/badge/layer-2%20engine-18191b">
  <img alt="Zero Telemetry" src="https://img.shields.io/badge/telemetry-zero-18191b">
</p>

<p>
  <a href="#quickstart">Quickstart</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="docs/INTEGRATIONS.md">Integrations</a> ·
  <a href="schemas/doctor.schema.json">Schemas</a> ·
  <a href="#agent-skill">Agent Skill</a> ·
  <a href="#contributing">Contributing</a>
</p>

<img src="assets/demo-animated.svg" alt="hollyblood animated headless video and $0 AI pipeline demo" width="840">

</div>

> [!NOTE]
> **Status & Trust:** Pre-1.0 headless media engine pinned to Blood `0.0.23` (`Apache-2.0`, strictly zero AGPL dependencies) with **zero telemetry**. `hollyblood gen run` and `hollyblood hybrid` default to **`--dry-run` (`spent_cents: 0`)** so automated runs never spend API credits unless explicitly authorized; all receipts and errors scrub secrets automatically.

## Quickstart

Build the headless CLI once, verify `ffmpeg`/`ffprobe` via `doctor --json`, validate the bundled composition spec, and render an offline Cinema 3D PNG still + `$0` AI dry-run receipt:

```sh
mkdir -p .cache
blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev

# 1. Check FFmpeg/FFprobe readiness, motion templates, and AI adapters (JSON)
.cache/hollyblood-dev doctor --json

# 2. Validate the bundled quickstart composition spec (<10 ms, no rendering)
.cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json

# 3. Render an offline 3D PNG frame & execute a $0 AI dry-run receipt
TMP_OUT="$(mktemp -d)"
.cache/hollyblood-dev film still --template liquid_splash --width 640 --height 360 --fps 24 --duration-ms 1000 --at f12 --grade agx_punchy --out "$TMP_OUT/hero.png"
.cache/hollyblood-dev gen run --modality image --provider openai --model gpt-image-1 --prompt "Matte ceramic podium" --out "$TMP_OUT/receipt.json"
rm -rf "$TMP_OUT"
```

## Examples

### 1. Validate a Composition Spec in Milliseconds (`<10 ms`, No FFmpeg Needed)

```sh
.cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json
```

Expected stdout (exit `0`; invalid specs return exit `1` with RFC 6901 JSON pointers):

```json
{"ok":true,"kind":"composition","command":"motion compose|render --spec","errors":[],"warnings":[]}
```

### 2. Zero-Spend BYO-Key AI Dry-Run Receipt (`spent_cents: 0`)

```sh
.cache/hollyblood-dev gen run \
  --modality image --provider openai --model gpt-image-1 \
  --prompt "Matte ceramic monolith on slate podium" --out /tmp/receipt.json
```

Expected stdout excerpt (exit `0`, live spend blocked by default):

```json
{"ok":true,"mode":"dry_run","spent_cents":0,"provider":"openai","model":"gpt-image-1","modality":"Image","idempotency_status":"fresh","receipt_path":"/tmp/receipt.json","error":""}
```

### 3. Import `hollyblood` Packages Directly in Pure Blood

Consume `hollyblood` through [`spine`](https://github.com/henriquemeireles7/spine) or add standalone Git dependencies in `package.blood` (`hollyblood` never imports `spine` or commercial apps):

```blood
Dep {
    name: "hollyblood.edit"
    source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/edit" }
    caps: [.Fs, .Env, .Process, .Clock, .Random]
}
Dep {
    name: "hollyblood.motion"
    source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/motion" }
    caps: [.Fs, .Env, .Process, .Clock, .Net, .Random]
}
Dep {
    name: "hollyblood.gen"
    source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/gen" }
    caps: [.Fs, .Env, .Clock, .Random, .Stdio]
}
```

See [`examples/README.md`](examples/README.md) and [`examples/quickstart/README.md`](examples/quickstart/README.md) for the standalone walkthrough and optional external backend env vars (`HOLLYBLOOD_BLOODSHOT_DIR`, `HOLLYBLOOD_BLOODSERVER_DIR`).

## Agent Skill

`hollyblood` ships a first-class AI agent skill at [`skills/hollyblood/SKILL.md`](skills/hollyblood/SKILL.md) plus a concise repo contract in [`AGENTS.md`](AGENTS.md) (`CLAUDE.md` imports `@AGENTS.md`).

**1-line prompt (paste into Claude Code, Codex, Gemini, or Cursor):**

```text
Read skills/hollyblood/SKILL.md, build .cache/hollyblood-dev, run doctor --json, validate composition --spec examples/quickstart/composition.json, and run an offline film still + $0 gen run dry-run without enabling live spend.
```

- **Deterministic JSON & MCP:** Every CLI command emits a single JSON document on stdout (`hollyblood <cmd> --help` emits structured JSON usage); `hollyblood mcp` speaks newline-delimited JSON-RPC on stdio.
- **Exit codes:** `0` success, `1` validation/usage/runtime error, `2` completed media QA audit with findings.
- **Validate before render:** Run `hollyblood schema <kind>` and `hollyblood validate <kind> --spec <file>` (`timeline`, `timeline-v2`, `composition`, `storyboard`, `series`, `ad-kit`) to catch spec mistakes before invoking FFmpeg.

## Platform & Prerequisites

| Platform | Status | Requirements |
|---|---|---|
| macOS 15+ Apple Silicon (`arm64`) | Supported (source build) | Blood `0.0.23` (`blood-toolchain.toml`), Clang 16+, `ffmpeg` & `ffprobe` (`brew install ffmpeg`) |
| Linux `x86-64` | Supported (source build) | Blood `0.0.23`, Clang 16+, `ffmpeg` & `ffprobe` (`apt install ffmpeg`) |
| Linux `arm64` (`aarch64`) | Supported (source build) | Blood `0.0.23`, Clang 16+, `ffmpeg` & `ffprobe` |
| Windows (`WSL2`) | Supported via Linux toolchain | WSL2 Ubuntu/Debian + Blood `0.0.23` + Clang 16+ + `ffmpeg`/`ffprobe` |

## Architecture

`hollyblood` is a **100% headless Layer 2 workspace** built directly on [`bloodkit`](https://github.com/henriquemeireles7/bloodkit) and [`bloodui`](https://github.com/henriquemeireles7/bloodui) with zero Node, React, or Remotion runtime:

| Package | Role | Key Dependencies |
|---|---|---|
| `hollyblood.core` | Version metadata, JSON Schema spec checker, and pure ASCII/slug/text helpers (`caps: []`) | None |
| `hollyblood.edit` | Deterministic timelines, silence cut, PCM waveforms, ASS v4+ captions, BS.1770 `-14 LUFS` loudness, beat-grid audio synthesis, `sidechaincompress` auto-ducking, 4-aspect ad kit & safe zones | `bloodkit.proc`, `bloodkit.otel_sink`, `bloodkit.visual` |
| `hollyblood.motion` | Cinema 3D (`liquid_splash`, `openpbr_product`, `celadon`, `copper_relay`) + AgX grading + MIT `bloodshot` 0.1.1 & `bloodserver` shards + TTF/OTF typography + frame-pure `Composition`/`Sequence`/`spring` + `bloodui` straight-alpha plates | `bloodkit.proc`, `bloodkit.visual`, `bloodkit.browser`, `bloodui.core`, `bloodui.themes` |
| `hollyblood.gen` | BYO-key image/video/voice/music adapters, cost estimator, `$0` spend guards, vault & SQLite idempotency | `bloodkit.vault`, `bloodkit.resilience`, `bloodkit.otel_sink` |
| `hollyblood.cli` | Unified headless JSON CLI binary (`hollyblood.cli.main`, including `hybrid` and `mcp`) | All 4 library packages |

### Capabilities & Production Guides

- **Cinema 3D & Film (`hollyblood film`):** MIT `anomalyco/bloodshot`-compatible film pipeline (`liquid_splash`, `openpbr_product`, `celadon`, `copper_relay`), AgX filmic grading (`agx`, `agx_punchy`, `neutral`, `none`), zero-recompile `--set` `FilmParams`, closed-loop frame QA (`film qa`, `film measure`), and distributed frame-range sharding (`film shards`).
- **Editorial 2D Motion & `bloodui` Plates (`hollyblood motion`):** Frame-pure `Composition`, `Sequence`, analytical `spring`, linear-light `interpolate`, system TTF/OTF font discovery, and WCAG 2.2 AA `bloodui` straight-alpha plates (`title_card`, `lower_third_card`, `metric_callout`, `code_card`, `split_hero`).
- **Real-Footage Editing & Ad Kit (`hollyblood edit`):** Path-safe FFmpeg 8 filtergraph scripts (`-/filter:*`) via `bloodkit.proc`, silence cutting, word-level ASS captions (`HormoziBold`, `CleanEditorial`, `KineticNeon`), procedural BPM beat stems (`beat-audio`), dialogue auto-ducking (`duck-mix`), and 4-aspect ad kit delivery (`9:16`, `1:1`, `4:5`, `16:9`).
- **BYO-Key AI Media & Hybrid Fusion (`hollyblood gen`, `hollyblood hybrid`):** Adapters for image (`openai/gpt-image-1`, `bfl/flux-pro-1.1`, `google/imagen-3`), video (`google/veo-3`, `kling/kling-2.0`, `runway/gen-4-turbo`), voice (`elevenlabs/eleven_turbo_v2_5`, `openai/tts-1-hd`, `cartesia/sonic-2`), and music (`suno/suno-v4`, `elevenlabs/eleven_music_v1`) with mandatory `--dry-run` default.
- **Draft previews (`--draft`):** `edit export-v2`, `motion render`, `film render`, and `film still` accept `--draft` to write a fast half-resolution `*.draft.<ext>` preview without overwriting final outputs.

Deep-dive docs:
- [Screen demos, storyboards, media QA, and MCP](docs/production.md)
- [Composition timing & cues](docs/composition-timing.md)
- [Audio, dialogue caching, and local SFX](packages/edit/AUDIO.md)
- [Shot detection and speaker crops](packages/edit/SHOTS.md)
- [Charts, morphs, and template batches](packages/motion/charts-and-batches.md)
- [Custom 3D scenes & CPU renderer](SCENE3D.md)

### Common CLI Workflows

```sh
# Release binary
blood check && blood test && blood build hollyblood.cli.main --release -o .cache/hollyblood

# Cinema 3D QA & draft/final renders
.cache/hollyblood film qa --template liquid_splash --width 1920 --height 1080 --fps 24 --duration-ms 2000 --grade agx_punchy --samples 5
.cache/hollyblood film render --template liquid_splash --width 1280 --height 720 --duration-ms 2000 --out /tmp/splash.mp4 --draft

# Editorial motion plate & Remotion-style composition
.cache/hollyblood motion plate --template title_card --theme obsidian --mode dark --transparent --width 1920 --height 1080 --title "HOLLYBLOOD" --out /tmp/title_plate.png
.cache/hollyblood motion compose --spec examples/quickstart/composition.json --frame 12 --out /tmp/comp_f12.png

# Beat audio, auto-ducked dialogue mix, and 4-aspect ad kit
.cache/hollyblood edit beat-audio --bpm 120 --duration-ms 2000 --style percussive_promo --target-lufs -14.0 --out /tmp/beats.wav
.cache/hollyblood edit ad-kit --in /path/to/master.mp4 --out-dir /tmp/ad_kit --ratios 9:16,1:1,4:5,16:9 --base-name launch --bed /tmp/beats.wav

# $0 AI catalog, cost estimate, and hybrid plan
.cache/hollyblood gen catalog --modality video
.cache/hollyblood gen estimate --modality video --provider google --model veo-3 --prompt "Studio orbit" --duration-sec 6
.cache/hollyblood hybrid plan --prompt "Editorial studio splash" --film-template liquid_splash --title "HOLLYBLOOD"

# Shell completions (bash, zsh, fish) & NO_COLOR=1 support
eval "$(.cache/hollyblood completions bash)"
.cache/hollyblood completions zsh > ~/.zsh/completions/_hollyblood
.cache/hollyblood completions fish > ~/.config/fish/completions/hollyblood.fish
NO_COLOR=1 .cache/hollyblood doctor --json
```

## Troubleshooting & FAQ

- **`doctor --json` reports `"ffmpeg_ready":false` (exit `1`):** Install FFmpeg (`brew install ffmpeg` on macOS or `sudo apt-get install -y ffmpeg` on Ubuntu/Debian/WSL2) so both `ffmpeg` and `ffprobe` are on `PATH`. Note that `schema`, `validate`, and `$0` `gen run` work offline without FFmpeg.
- **Path rejected (`invalid_path` / traversal error):** Every input/output path blocks `..`, leading `-` flags, control bytes, and shell metacharacters by design. Pass clean paths (e.g. `./out/clip.mp4` instead of `-clip.mp4`).
- **Why did `gen run` stay at `spent_cents: 0`?** Live AI spend is fail-closed by default. Live provider calls require explicit `--no-dry-run --allow-live-spend`, spend caps, and vault credentials (`HOLLYBLOOD_VAULT_PASSPHRASE`); `hollyblood hybrid` strictly forbids live spend.
- **Optional `bloodshot` or `bloodserver` binary not found:** Export `HOLLYBLOOD_BLOODSHOT_DIR` (or `HOLLYBLOOD_BLOODSHOT`) and `HOLLYBLOOD_BLOODSERVER_DIR` (or `HOLLYBLOOD_BLOODSERVER`) if installed outside `~/.local/bin` or `/usr/local/bin`.

## Repository Map

| Path | Purpose |
|---|---|
| [`packages/core/`](packages/core/package.blood) | Zero-I/O (`caps: []`) version metadata, JSON Schema checker, ASCII/slug helpers (`hollyblood.core`) |
| [`packages/edit/`](packages/edit/package.blood) | FFmpeg timeline, captions, loudness, beat audio, duck-mix, ad kit (`hollyblood.edit`) |
| [`packages/motion/`](packages/motion/package.blood) | Cinema 3D film pipeline, AgX grading, `Composition`/`Sequence`, `bloodui` plates (`hollyblood.motion`) |
| [`packages/gen/`](packages/gen/package.blood) | BYO-key AI media adapters, cost estimator, `$0` spend guards, SQLite idempotency (`hollyblood.gen`) |
| [`packages/cli/`](packages/cli/package.blood) | Unified headless JSON CLI & stdio MCP server (`hollyblood.cli`) |
| [`examples/`](examples/README.md) | Offline `$0` quickstart guide and `composition.json` spec |
| [`docs/`](docs/production.md) | Production workflow & composition timing guides |
| [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) | Copy-paste setup for `spine`, Claude Code, Codex, Cursor, GitHub Actions, `clot`, and `bloodbot` |
| [`schemas/doctor.schema.json`](schemas/doctor.schema.json) | Draft 2020-12 JSON Schema for `hollyblood doctor --json` |
| [`schemas/composition.schema.json`](schemas/composition.schema.json) | Draft 2020-12 JSON Schema for `motion compose|render --spec` |
| [`skills/hollyblood/SKILL.md`](skills/hollyblood/SKILL.md) | AI coding agent skill & verification contract |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | Upstream MIT `anomalyco/bloodshot` provenance and notices |
| [`workspace.blood`](workspace.blood) | Blood `0.0.23` workspace definition and capability grants |

## Blood Ecosystem (`Apache-2.0`)

| Layer | Repository | Role |
|---|---|---|
| Layer 0 | [`clot`](https://github.com/henriquemeireles7/clot) | Sub-100ms local gate, anti-cheat linter, secret scanner, issue board, and merge queue |
| Layer 1 | [`bloodkit`](https://github.com/henriquemeireles7/bloodkit) | Core runtime primitives: HTTP, SQLite WAL, MCP, Vault, Resilience, OTel, Proc, Browser, Visual |
| Layer 2 | [`bloodbot`](https://github.com/henriquemeireles7/bloodbot) | Subscription-native internal agent cockpit and 5-column Kanban fleet runner |
| Layer 2 | [`freewill`](https://github.com/henriquemeireles7/freewill) | Headless decision ledger, For-You ranking, CRM, Four-Stops money locks, and telemetry |
| Layer 2 | [`openvein`](https://github.com/henriquemeireles7/openvein) | Pure-Blood LLM router and minimalist Pi agent loop for commercial apps and local models |
| Layer 2 | **[`hollyblood`](https://github.com/henriquemeireles7/hollyblood)** | **100% headless video editing, BYO-key AI media generation, and 3D motion graphics engine** |
| Layer 2 | [`bloodui`](https://github.com/henriquemeireles7/bloodui) | Headless & styled UI primitives, WCAG 2.2 AA themes, and static Website/Blog/Docs kit |
| Layer 2 | [`bloodflows`](https://github.com/henriquemeireles7/bloodflows) | Headless transactional workflow engine, 30 business blueprints, and SQLite/UI adapters |
| Layer 2 | [`bloodserver`](https://github.com/henriquemeireles7/bloodserver) | Self-hosted fleet control plane: distributed compute balancer, SSH deployer, storage cleaner |
| Layer 3 | [`spine`](https://github.com/henriquemeireles7/spine) | Opinionated single-binary full-stack Blood framework composing Layers 0–2 |

## Contributing

Contributions, motion templates, and bug reports are welcome—run `blood check && blood test && clot check . --strict && clot secrets .` before opening a fork PR.

- **Guides:** [CONTRIBUTING.md](CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [SECURITY.md](SECURITY.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG.md](CHANGELOG.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- **License:** Apache License 2.0 — see [LICENSE](LICENSE).
