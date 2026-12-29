# Integrating `hollyblood`

Copy-paste recipes for wiring `hollyblood` (100% headless video editing, BYO-key AI media generation, and 3D motion graphics) into [`spine`](https://github.com/henriquemeireles7/spine), Claude Code, Codex, Cursor, GitHub Actions, and sibling Blood repos (`clot`, `bloodbot`).

> **Schemas & Shell Completions:**
> - JSON Schemas: [`schemas/doctor.schema.json`](../schemas/doctor.schema.json) · [`schemas/composition.schema.json`](../schemas/composition.schema.json) (and runtime `hollyblood schema <kind>`)
> - Shell Completions: `eval "$(hollyblood completions bash)"` · `hollyblood completions zsh` · `hollyblood completions fish`
> - ANSI-Free Output: set `NO_COLOR=1` in CI or scripts to strip any ANSI escapes.
> - Product docs: `https://hollyblood.getzeny.app`

---

## 1. `spine` (Layer 3 Full-Stack Framework)

Compose `hollyblood.edit`, `hollyblood.motion`, and `hollyblood.gen` inside a `spine` application's `package.blood` for headless video rendering, Ad Kit exports, and `$0`-safe AI generation receipts:

```blood
Package {
    name: "my_spine_media_app"
    version: "0.1.0"
    entry: "my_spine_media_app.main"
    toolchain: "0.0.23"
    caps: [.Fs, .Env, .Stdio, .Clock, .Process, .Net, .Random]
    deps: [
        Dep { name: "hollyblood.core", source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/core" }, caps: [] }
        Dep { name: "hollyblood.edit", source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/edit" }, caps: [.Fs, .Env, .Process, .Clock, .Random] }
        Dep { name: "hollyblood.motion", source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/motion" }, caps: [.Fs, .Env, .Process, .Clock, .Net, .Random] }
        Dep { name: "hollyblood.gen", source: .Git { url: "https://github.com/henriquemeireles7/hollyblood.git", branch: "main", path: "packages/gen" }, caps: [.Fs, .Env, .Clock, .Random, .Stdio] }
    ]
}
```

---

## 2. Claude Code (`CLAUDE.md`, `SKILL.md` & Stdio MCP)

Wire `hollyblood mcp` into `.mcp.json` for deterministic headless media tooling:

```json
{
  "mcpServers": {
    "hollyblood": {
      "command": "./.cache/hollyblood-dev",
      "args": ["mcp"],
      "env": {
        "NO_COLOR": "1"
      }
    }
  }
}
```

And add this contract to `CLAUDE.md`:

```markdown
## Headless Media Engine (`hollyblood`)
- Read `skills/hollyblood/SKILL.md` before editing or generating specs.
- Always validate specs first (<10 ms, zero FFmpeg): `.cache/hollyblood-dev validate composition --spec <file>`.
- Keep `gen run` and `hybrid` in `--dry-run` (`spent_cents: 0`) unless live spend is explicitly approved.
- Never add UI/frontend code or import `spine`/apps into `hollyblood`.
```

---

## 3. Codex (`AGENTS.md`)

```markdown
## `hollyblood` Verification Contract
1. Build `.cache/hollyblood-dev` and verify `NO_COLOR=1 .cache/hollyblood-dev doctor --json` against `schemas/doctor.schema.json`.
2. Validate composition JSON files against `schemas/composition.schema.json` and `hollyblood validate composition --spec <file>` before invoking FFmpeg.
3. Run `blood check && blood test` (including `cli_table_tests.blood` command-table drift checks) on every CLI edit.
```

---

## 4. Cursor (`.cursor/mcp.json` & `.cursor/rules/hollyblood.mdc`)

```json
{
  "mcpServers": {
    "hollyblood": {
      "command": "./.cache/hollyblood-dev",
      "args": ["mcp"],
      "env": {
        "NO_COLOR": "1"
      }
    }
  }
}
```

---

## 5. GitHub Actions (`.github/workflows/hollyblood-ci.yml`)

```yaml
name: hollyblood CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    env:
      NO_COLOR: "1"
    steps:
      - uses: actions/checkout@v4
      - name: Install FFmpeg
        run: sudo apt-get update && sudo apt-get install -y ffmpeg
      - name: Check, test, and build CLI
        run: |
          blood check
          blood test
          mkdir -p .cache
          blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev
      - name: Run $0 offline smoke checks & shell completions
        run: |
          .cache/hollyblood-dev doctor --json
          .cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json
          .cache/hollyblood-dev gen run --modality image --provider openai --model gpt-image-1 --prompt "CI smoke" --out /tmp/hb-receipt.json
          .cache/hollyblood-dev completions bash > /dev/null
          .cache/hollyblood-dev completions zsh > /dev/null
          .cache/hollyblood-dev completions fish > /dev/null
```

---

## 6. Sibling Blood Repos (`clot` & `bloodbot`)

- **With [`clot`](https://github.com/henriquemeireles7/clot) (Layer 0):**
  Run `clot check . --strict --format json && clot secrets . --format json` to block skipped tests and verify zero leaked API keys in receipts or fixtures.
- **With [`bloodbot`](https://github.com/henriquemeireles7/bloodbot) (Layer 2):**
  `bloodbot` creative workers invoke `hollyblood` over CLI or stdio MCP (`hollyblood mcp`) to validate composition specs, render `--draft` previews, run automated picture QA (`hollyblood film qa`, `hollyblood qa`), and emit `$0` dry-run receipts before any founder-approved paid render.
