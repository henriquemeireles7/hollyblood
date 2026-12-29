# `hollyblood` 60-Second Quickstart

Verify FFmpeg readiness, validate a standalone motion composition spec, render a deterministic 3D PNG frame, and run a `$0` BYO-key dry-run receipt—completely offline with zero API keys.

## 1. Build the Headless CLI

Requires the Blood toolchain pinned in [`blood-toolchain.toml`](../../blood-toolchain.toml), Clang 16+, and `ffmpeg`/`ffprobe` on `PATH`.

```sh
mkdir -p .cache
blood build hollyblood.cli.main --dev -o .cache/hollyblood-dev
```

## 2. Run Diagnostics & Offline Demo ($0)

```sh
# 1. Verify FFmpeg/FFprobe, motion templates, and AI adapters (pure JSON on stdout)
.cache/hollyblood-dev doctor --json

# 2. Validate the bundled composition spec without rendering
.cache/hollyblood-dev validate composition --spec examples/quickstart/composition.json

# 3. Render a deterministic Cinema 3D PNG hero frame into a temp directory
TMP_OUT="$(mktemp -d)"
.cache/hollyblood-dev film still \
  --template liquid_splash --width 640 --height 360 --fps 24 --duration-ms 1000 \
  --at f12 --grade agx_punchy --out "$TMP_OUT/hero.png"

# 4. Run a $0 AI media dry-run receipt (live spend is blocked unless explicitly enabled)
.cache/hollyblood-dev gen run \
  --modality image --provider openai --model gpt-image-1 \
  --prompt "Matte ceramic monolith on slate podium" \
  --out "$TMP_OUT/receipt.json"

ls -lh "$TMP_OUT"
rm -rf "$TMP_OUT"
```

## 3. Optional External Backend Env Vars

If you install the optional `bloodshot` binary or `bloodserver` Metal offload CLI outside `~/.local/bin` or `/usr/local/bin`, point `hollyblood` at them via environment variables (zero hardcoded paths):

```sh
export HOLLYBLOOD_BLOODSHOT_DIR="/path/to/bin"    # or HOLLYBLOOD_BLOODSHOT="/path/to/bloodshot"
export HOLLYBLOOD_BLOODSERVER_DIR="/path/to/bin"  # or HOLLYBLOOD_BLOODSERVER="/path/to/bloodserver"
```

## 4. Import `hollyblood` as a Standalone Blood Library

Add standalone Git dependencies to your app's `package.blood` (or consume via [`spine`](https://github.com/henriquemeireles7/spine)):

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
