# `hollyblood` Examples

Every example in this directory runs **offline at `$0` spend** with zero API keys and zero UI/Node runtime.

## Index

| Path | What it demonstrates | Run it |
|---|---|---|
| [`quickstart/README.md`](quickstart/README.md) | 60-second headless CLI walkthrough: `doctor --json`, spec validation, Cinema 3D PNG still, `$0` AI dry-run receipt, optional backend env vars, and `package.blood` library imports | Follow step-by-step |
| [`quickstart/composition.json`](quickstart/composition.json) | 640×360 @ 12 fps animated bar-chart `Composition` spec (`W1`–`W4`, 24 frames) for `validate composition` and `motion compose` | `.cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json` |

## Build the Dev CLI Once

```sh
mkdir -p .cache
blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev
.cache/hollyblood-dev doctor --json
```
