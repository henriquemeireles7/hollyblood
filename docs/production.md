# From source clips to a checked export

Use local files and run these examples from their directory. The examples assume the binary is on your PATH. Run `hollyblood doctor` to check FFmpeg and ffprobe. The SVG and caption paths require compatible FFmpeg builds with librsvg and libass.

## Direct a recording

Save the following as `events.json`. Coordinates range from 0 to 1 in the original recording. Times increase from the first source frame. Include only shortcuts you intend to display.

```json
{
  "aspect_ratio": "9:16",
  "fps": 24,
  "events": [
    {"kind":"move","at_ms":0,"x":0.1,"y":0.3},
    {"kind":"click","at_ms":400,"x":0.2,"y":0.4},
    {"kind":"key","at_ms":900,"key":"Ctrl + S"},
    {"kind":"click","at_ms":1500,"x":0.7,"y":0.5}
  ]
}
```

```sh
hollyblood motion demo --plan --spec events.json --duration-ms 3000 --pointer-out trace.ass
hollyblood motion demo --spec events.json --in recording.mp4 --out demo.mp4
hollyblood qa demo.mp4 --aspect 9:16
```

The director follows recorded positions, groups nearby clicks and animates a cursor, rings and a bezel. Choose `16:9` for landscape. Allow up to ten minutes, 20,000 events and 64 focus regions. To sample a reusable component independently, run `hollyblood motion component --spec sample.json` with this input.

```json
{"component":{"fields":[{"name":"title","field_type":"str"}],"states":[{"state":"enter"}]},"bindings":[{"name":"title","value":"Studio"}],"frame":8}
```

## Plan or assemble a story

Save as `story.json`. The two planning calls below compare the same shots without opening provider connections. Prices in cents are catalog estimates. Each AI shot inherits the previous end image when its own start image is omitted.

```json
{
  "references": {"seed":123,"product":"cinema.png"},
  "dialogue_path": "voice.wav",
  "shots": [
    {"kind":"film","duration_ms":500,"camera":{"kind":"orbit","amount":36.0},"keyframes":{"end":"cinema.png"}},
    {"kind":"ai","duration_ms":1000,"prompt":"turntable","media":"turntable.mp4","camera":{"kind":"dolly","amount":0.8}},
    {"kind":"plate","duration_ms":500,"prompt":"Create today"}
  ]
}
```

```sh
hollyblood storyboard --spec story.json --dry-run
hollyblood storyboard --spec story.json --quality final_master --dry-run
hollyblood storyboard --spec story.json --quality final_master --out master.mp4
hollyblood qa master.mp4 --aspect 16:9
```

For the render, supply a local PNG still, a video covering the AI shot and a two-second dialogue mix. Use new output paths. The draft uses half-size even dimensions. The master uses the platform dimensions. A storyboard accepts 1–64 shots of 100–60,000 ms each, up to ten minutes total.

The plan records pan, tilt, orbit, zoom and dolly samples, a locked seed and provider-specific conditioning data. Local film templates implement static or orbit motion. AI footage is supplied locally, with still frames at requested boundaries. Reference conditioning, paid generation and voice synthesis do not run inside this command. Visual identity across generated shots depends on the supplied footage.

## Inspect the result

`hollyblood qa video.mp4` inspects every decoded frame on a 32×18 luminance grid, up to 108,000 frames. It checks black frames, frozen runs, rapid luminance changes, stream duration differences, loudness and true peak. The flash check is an SDR screening heuristic. Timing estimates use the reported frame rate. A silent video stream with no audio is reported as `absent`.

For platform resolution and placement, save a profile as `profile.json` and run `hollyblood qa master.mp4 --profile profile.json`. Boxes are supplied by the editor in output pixels. The profile replaces the `--aspect` option.

```json
{"aspect_ratio":"16:9","boxes":[{"x":200,"y":120,"width":640,"height":120}],"max_drift_ms":80,"freeze_ms":1000}
```

Use exit code 0 for a pass, 1 for an invalid request or decode failure, and 2 for a completed audit with findings. Inspect `failures` before publishing. Intentional stills can trigger the freeze threshold.

## Editing, rendering and interchange

```sh
hollyblood edit transcribe interview.mp4 --model model.bin --out words.json
hollyblood edit disfluency --transcript words.json
hollyblood edit transcript-cut --in interview.mp4 --transcript words.json --remove-fillers --out cut.mp4
hollyblood edit captions-kinetic --transcript words.json --ass-out words.ass --mode pill
hollyblood edit speed-ramp --in interview.mp4 --points 0:1,2000:2,4000:1 --out ramp.mp4
hollyblood edit export-v2 --spec tracks.json --progress
hollyblood series plan --spec series.json
hollyblood graph plan --spec graph.json
hollyblood graph run --spec graph.json --cache-dir .hollyblood-cache
hollyblood edit codecs
hollyblood edit otio-export --spec timeline.json > edit.otio
hollyblood edit otio-import --in edit.otio > imported.json
```

Speech transcription requires a local whisper.cpp executable and model. Multi-track export accepts TimelineV2Spec. OTIO exchange uses the original TimelineSpec with a single video track, explicit clip end times and audio layers. Check the command exit status before using redirected files. Hardware encoder discovery includes trial encodes. The automatic profile can fall back to software.

To export a graded video run `hollyblood edit grade --spec grade.json`. The optional `grade.lut_cube_path` points to a local 3D .cube file.

```json
{"input_path":"clip.mp4","output_path":"graded.mp4","codec":"libx264","grade":{"exposure":0.25,"contrast":1.05}}
```

## Connect an MCP client

Start `hollyblood mcp` over standard input and output. Each request occupies one line. The server exposes offline planning and estimates. Paid generation is excluded. File paths resolve on the host running the server.

```jsonl
{"jsonrpc":"2.0","id":1,"method":"tools/list"}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"hollyblood_plan_storyboard","arguments":{"spec":"story.json"}}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"hollyblood_plan_demo","arguments":{"spec":"events.json","duration_ms":3000}}}
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"hollyblood_qa","arguments":{"path":"master.mp4","aspect":"16:9"}}}
```

Use `hollyblood_film_qa` for template sampling. The earlier `hollyblood_qa` call with a film spec and no media path remains available.
