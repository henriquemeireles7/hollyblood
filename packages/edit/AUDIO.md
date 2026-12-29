# Dialogue, alignment and sound effects

Save this two-speaker script as `script.json`.

```json
{"turns":[
  {"speaker_id":"host","text":"Are we rolling?","pause_after_ms":200,"caption_hex":"#80D8FF"},
  {"speaker_id":"guest","text":"We are."}
]}
```

```sh
hollyblood gen dialogue --script script.json --cache lines.sqlite --out report.json
hollyblood edit align --audio interview.wav --text-file script.txt --speaker host --captions
hollyblood edit sfx --preset whoosh --duration-ms 1200 --out whoosh.wav
```

The default dialogue run estimates word times locally and spends nothing. It stores line metadata and text in the SQLite cache. Keep that file private. The next turn starts after the previous one, plus `pause_after_ms` (default 250) minus `overlap_ms` (default 0), clamped to the previous start.

For live speech, set each turn's `voice_id` and provide an ElevenLabs key through the vault. This costs money and requires both `--no-dry-run` and `--allow-live-spend`. Set `--max-cost-cents` for the whole run and use `--archive-dir` to retain the clips. Only reports containing local audio paths can be mixed.

```sh
hollyblood edit dialogue-mix --report live.json --out conversation.wav --bed room.wav --lufs -14
```

The mixer accepts up to 64 clips. Omit `--bed` for speech only. Offline effects include `click`, `impact`, `riser` and `whoosh`.

Alignment estimates times from sound energy for recordings up to 15 minutes. It cannot verify the script. Add `--model whisper.bin` to use local whisper.cpp word times and fail on mismatched words. The input text here is plain text, separate from the dialogue JSON.
