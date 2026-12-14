## One file per part

`avsegmenter cut` writes one file per part from an analysis, each measured and brought to a
loudness target, with the treatment the part deserves:

- A part that is mostly speech is levelled first, because people sharing one microphone in a room
  arrive at different levels. On the two defences the voices spanned 10.9 LU, several of those
  inside a single part.
- A part that is mostly music is given the gain and a limiter that should never engage, and nothing
  else, since its dynamics are the content.

`--target` moves the target from the web figure of -16 LUFS to broadcast delivery at -23 LUFS;
`--plain` turns the levelling off everywhere. The measurements and the reasoning are in
`docs/loudness.md` in the repository.

## Captions

Each file gets a `.vtt` of its own, since the transcript is timed against the whole recording and a
part cut out of it starts at zero. `avsegmenter captions` does the same for files cut with something
else, from an index or from `--span NAME=START:END`.

The cues are subtitles rather than transcriber output:

- wrapped to two lines of 42 characters;
- split where a segment runs past that or past seven seconds;
- never overlapping;
- carrying the speaker's name where a new voice takes over.
