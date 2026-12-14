## Install

```bash
pip install -e .                       # plus the three toolboxes and their [ml] extras
pip install ultralytics speechbrain av # people detection, speaker turns, codec motion vectors
# transcripts: any interpreter with faster-whisper, passed with --whisper-python
```

ffmpeg with Chromaprint must be on the path. A GPU makes the PANNs, YOLO, Whisper and ECAPA stages
fast (an 87-minute concert: about three minutes plus MGT motion tracks); a CPU works, slower.

## Run

```bash
avsegmenter concert.mp4 -o analysis --programme kjoreplan.docx --metadata curated.json
avsegmenter defence.mp4 -o analysis --profile talk --programme acts.json --metadata curated.json --no-checksum
avsegmenter cut analysis --stem laczko                  # one file per part, levelled, with its own .vtt
avsegmenter captions analysis --index trim/parts.json   # captions for files cut elsewhere
avsegmenter highlights analysis --pieces pieces.json --programme acts.json   # 1-2 min of excerpts, editable
```

## Options

| Option | What it does |
|---|---|
| `--profile concert\|talk` | tuning defaults only; nothing is gated by the profile |
| `--programme` | a `.docx` running-order table or a JSON list of acts |
| `--metadata curated.json` | what a person decided (rights, privacy, speaker names); never overwritten |
| `--speakers N` | the number of voices, when the clustering merges or splits them |
| `--diarize auto\|always\|never` | speaker turns; `auto` runs them when there are five minutes of talk |
| `--slides` | reads the projection every ten seconds (needs easyocr) |
| `--video-url`, `--base-url`, `--identifier` | where the player finds the video, and identifiers for the exports |
| `--bag` | a BagIt 1.0 bag for deposit |
| `--no-checksum` | skips the SHA-256 of the source, which takes minutes for a large file |
| `--motion-tracks` | forces MGT motion tracks above the pixel-frame budget |
| `--skip video,speech,fingerprint,speakers,export` | leaves stages out |
| `--whisper-python`, `--device` | the interpreter with faster-whisper, and the device for the models |

## Python

```python
from pathlib import Path
from avsegmenter import Config
from avsegmenter.pipeline import run
from avsegmenter.exports import write_all

data = run(Path("concert.mp4"), Path("analysis"), Config(profile="concert"), programme_path="kjoreplan.docx")
rec = write_all(Path("analysis"), Path("concert.mp4"), base_url="https://example.org/rec/1", bag=True)
```

## Tests

```bash
python -m pytest tests
```

The tests cover fusion, parts, roles, stage detection, research importers, loudness and QC parsing,
captions, and the exports, including EBUCore structure, IIIF shape, JAMS, METS and bag integrity.
