# Rendering charts, shapes and batches

## Render three scenes from one CSV

Save this as `chart.csv`.

```csv
label,value
Jan,14
Feb,35
Mar,26
Apr,64
May,50
Jun,85
```

Save the composition as `charts.json`.

```json
{
  "width": 320, "height": 180, "fps": 12, "duration_in_frames": 36,
  "sequences": [
    {"kind":"chart","id":"bars","chart":{"style":"bar"},"x_pct":0.1,"y_pct":0.1,"width_px":256,"height_px":144,"duration_in_frames":12,"exit_frames":2},
    {"kind":"chart","id":"trend","chart":{"style":"line"},"x_pct":0.1,"y_pct":0.1,"width_px":256,"height_px":144,"from_frame":12,"duration_in_frames":12,"exit_frames":2},
    {"kind":"chart","id":"callout","chart":{"style":"counter"},"x_pct":0.1,"y_pct":0.1,"width_px":256,"height_px":144,"font_size_px":42,"from_frame":24,"duration_in_frames":12,"exit_frames":2}
  ]
}
```

```sh
hollyblood motion compose --spec charts.json --chart-csv chart.csv --cache-dir chart-cache --out charts.mp4
```

Change the counter font size to 55 and repeat the command. The first two segments stay in the local SQLite cache. A third render with the same input can reuse all three. Check `segment_count` and `cache_hits` in the result. Cache mode splits at sequence starts and ends, up to 64 intervals. Use a separate cache directory per machine and font setup. Remove `--cache-dir` to skip this step.

Bar, line, area, counter and funnel charts support 1 to 128 nonnegative data points. Lines and areas need two or more. The counter shows the final point rounded to a whole number. To override the CSV for one chart, add `"points":[{"label":"A","value":12},{"label":"B","value":24}]` inside its `chart` object. Labels and values render in input order.

## Morph a closed shape

Use a `"kind":"morph"` sequence with `morph_from` and `morph_to` arrays. Each knot has an anchor `p` and optional outgoing Bézier controls `a` and `b`. Both control the edge from this anchor to the next. Omit them for straight edges. Coordinates are fractions of the layer width and height. The renderer closes each path and aligns its direction, start and number of edges. Use 3 to 128 knots per contour.

```json
{
  "kind": "morph",
  "duration_in_frames": 60,
  "width_px": 280, "height_px": 280,
  "morph_from": [{"p":{"x":0,"y":0}},{"p":{"x":1,"y":0}},{"p":{"x":1,"y":1}},{"p":{"x":0,"y":1}}],
  "morph_to": [{"p":{"x":0.5,"y":0}},{"p":{"x":1,"y":1}},{"p":{"x":0,"y":1}}]
}
```

Use FFmpeg with librsvg for animated compositions. Library callers can use `parse_composition_json` or `compile_composition` before rendering.

## Export a batch of title cards

Save this as `plate.json`.

```json
{"kind":"plate","output":"{{slug}}.mp4","plate":{"template":"title_card","title":"{{title}}","width":1280,"height":720},"fps":24,"duration_ms":1000}
```

Put one row per output in `titles.csv`.

```csv
slug,title
intro,Start here
end,What happens next
```

```sh
hollyblood batch --template plate.json --data titles.csv --jobs 3 --out-dir cards --dry-run
hollyblood batch --template plate.json --data titles.csv --jobs 3 --out-dir cards
hollyblood motion plate --template title_card --title "What happens next" --fit shrink --out card.png
```

Each quoted placeholder receives an escaped string from the row. Use distinct output names. JSONL data is supported too. Plate and motion batches can run in parallel. Whole composition and timeline specs run sequentially with `--kind composition` or `--kind timeline`. For a single plate, the available fit modes are `shrink`, `wrap` and `ellipsis`.
