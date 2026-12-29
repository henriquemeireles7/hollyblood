# Timing a composition to speech

Run `hollyblood motion compose --spec scene.json --out demo.mp4` with FFmpeg and librsvg.
Save this example as `scene.json`.

```json
{
  "width": 640,
  "height": 360,
  "duration_in_frames": 100,
  "fps": 25,
  "events": [
    {
      "name": "feature_reveal",
      "ms": 400
    }
  ],
  "sequences": [
    {
      "id": "feature",
      "at": "@feature_reveal",
      "kind": "code_diff",
      "x_pct": 0.1,
      "y_pct": 0.12,
      "width_px": 510,
      "height_px": 245,
      "font_size_px": 26,
      "duration_in_frames": 80,
      "steps": [
        {
          "frame": 0,
          "lines": [
            "pub fn run() {",
            "  return task()",
            "}"
          ]
        },
        {
          "frame": 24,
          "highlight": 3,
          "lines": [
            "pub fn run() {",
            "  let input = query()",
            "  let job = parse(input)",
            "  return task()",
            "}"
          ]
        },
        {
          "frame": 48,
          "scroll": 1,
          "lines": [
            "pub fn run() {",
            "  let input = query()",
            "  return task()",
            "}"
          ]
        }
      ]
    },
    {
      "id": "tag",
      "kind": "badge",
      "badge": "V2",
      "at": "@feature_reveal",
      "x_signal": "feature.x + 396",
      "y_signal": "feature.y + feature.height + 8",
      "duration_in_frames": 80
    }
  ]
}
```

Change `feature_reveal` from 400 to 800 milliseconds to move both layers ten frames at 25 fps. Each code snapshot uses a local frame, or an absolute `at` cue with optional signed `offset_ms`. A snapshot replaces the lines. Highlight counts from one. Scroll counts whole lines from zero. The lexer colors common keywords and whole-line // comments.

Use `--transcript speech.json` or `--beats grid.json` with the outputs from `edit transcribe` and `edit beats`. Refer to word and beat starts as `@word:0` and `@beat_0`. Both start at zero. Library callers use `compile_composition` before rendering or parse JSON with `parse_composition_json`.

Position expressions sum pixel values and prior layer properties. Width and height come from explicit `width_px` and `height_px`. Set `rms` to an array of normalized envelope samples, one per output frame. A layer with `rms_gain` of 0.3 grows by up to 30 percent around its origin. Missing samples leave the layer at its normal size.
