# Changelog

All notable changes to `hollyblood` are documented in this file.

## [Unreleased]

### Added
- Standalone newcomer quickstart example and sample composition spec in [`examples/quickstart/`](examples/quickstart/README.md).
- Contributor and coding-agent contract in [`AGENTS.md`](AGENTS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SECURITY.md`](SECURITY.md), and `.github/ISSUE_TEMPLATE/`.
- `--json` flag alias on `hollyblood doctor` alongside default JSON stdout output.
- Portable `HOLLYBLOOD_BLOODSHOT_DIR` and `HOLLYBLOOD_BLOODSERVER_DIR` environment variable discovery alongside `$HOME` and relative `./.local/bin/` fallbacks.

### Changed
- Aligned repository `LICENSE` and documentation to `Apache-2.0` while preserving third-party MIT attribution for vendored `anomalyco/bloodshot` primitives in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Reordered [`README.md`](README.md) with an above-the-fold 60-second quickstart and an explicit AI Agent Contract section.

### Fixed
- Removed hardcoded personal binary paths from `packages/motion/src/bloodshot_backend.blood`.

## [0.1.0] - 2026-12-29

### Added
- 5-package 100% headless pure-Blood workspace (`hollyblood.core`, `hollyblood.edit`, `hollyblood.motion`, `hollyblood.gen`, `hollyblood.cli`) pinned to Blood `0.0.23`.
- Cinema 3D & Film pipeline (`hollyblood film`) with OpenPBR-inspired studio shading, analytical AgX grading, zero-recompile `--set` parameters, frame QA, and distributed `bloodserver` frame-range sharding.
- Editorial 2D motion (`hollyblood motion`) with frame-pure `Composition`/`Sequence`/`spring`/`interpolate`, TTF/OTF font discovery, WCAG 2.2 AA `bloodui` straight-alpha plates, and vendored MIT `anomalyco/bloodshot` math/easing/color primitives.
- FFmpeg 8 real-footage editing (`hollyblood edit`) with `TimelineSpec`, silence cut, PCM waveforms, word-level ASS captions, 2-pass BS.1770 `-14 LUFS` loudness normalization, procedural BPM beat audio, sidechain auto-ducking, and 4-aspect ad kits.
- BYO-key AI media adapters (`hollyblood gen`) and offline hybrid fusion (`hollyblood hybrid`) with fail-closed `$0` `--dry-run` defaults, secret redaction, JSON Schema validation (`schema` / `validate`), and stdio MCP server (`hollyblood mcp`).
