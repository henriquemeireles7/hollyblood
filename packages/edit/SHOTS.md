# Shot detection and speaker crops

```sh
hollyblood edit shots --in interview.mp4 --threshold 10 --out cuts.json
hollyblood edit reframe --in interview.mp4 --track boxes.json --auto-cuts --out vertical.mp4
hollyblood edit highlights --transcript words.json --top 5 --audio speech.wav --out best.json
```

Use new output filenames to avoid overwriting source media or transcripts. Reframing uses a supplied track of active subjects. Choose the active speaker in each sample or export boxes from your detector. The crop follows the center of the supplied rectangle, clamped to the source edges. Positions and sizes are fractions of the source frame, measured from the top left. Sample times start at zero and must increase. For a two-second clip, save this example as `boxes.json`.

```json
{"active":[
  {"at_ms":0,"x":0.2,"y":0.25,"width":0.1,"height":0.5,"speaker_id":"a"},
  {"at_ms":1000,"x":0.7,"y":0.25,"width":0.1,"height":0.5,"speaker_id":"b"}
]}
```

By default the view moves smoothly. Add `"cuts_ms":[1000]` alongside `active` to jump at an exact cut, or use `--auto-cuts` to detect cuts with FFmpeg. Use one method at a time. Add a `secondary` array with the same format as `active` for two stacked views. The output is 9:16. Frame numbers are estimates for variable-rate sources. Use clips up to an hour and split long camera moves before reaching 10,000 crop commands per view.

Highlights takes an `edit transcribe` document or an array of timed words. It ranks complete, nonoverlapping sentences by English hook and contrast words, question marks, surrounding pauses and optional audio peaks. Output includes each score component. Earlier sentences win ties. Omit `--audio` to rank by the transcript only.
