![A collage of avsegmenter outputs for two example recordings, a pianist and a dancer: the web player with its timeline, a motiongram, a keyframe, a videogram, the parts, pieces and segments as bands, and the research tracks](https://raw.githubusercontent.com/fourMs/avsegmenter/main/docs/img/avsegmenter_readme.png)

avsegmenter segments audio–video recordings of events (concerts, lectures, PhD defences, panels)
into parts, pieces, speaker turns and segments, describes each, and exports a web player and
standard archival metadata. It runs locally, and nothing leaves the machine unless asked to.

It is built on three toolboxes from the fourMs lab at the University of Oslo:
[musicalgestures (MGT)](https://github.com/fourMs/MGT-python) for the video side,
[ambiscape](https://github.com/fourMs/ambiscape) for sound-event tagging and level features, and
[musiscape](https://github.com/fourMs/musiscape) for the music side and the segmentation chain.

## Wiki contents

- [[Install and Run]]: installation, the command line, the options and the Python entry points
- [[Outputs]]: what one recording's analysis folder holds
- [[Parts, Pieces and Turns|Parts-Pieces-and-Turns]]: the one hierarchy every recording is described in, and how parts
  are found and named
- [[How the Segmentation Works]]: from AudioSet tags every 2 s to pieces
- [[Cutting, Loudness and Captions|Cutting-Loudness-and-Captions]]: one levelled file per part, each with its own captions
- [[Highlights]]: a short video of excerpts, from naming the pieces to a 4K render
- [[What It Can and Cannot Tell]]: each question with the reliability measured on the test
  recordings
- [[Look and Feel]]: the player's styling and how another institution changes it

The reference documents stay in the repository's `docs/` folder: `architecture.md` (stages, caches,
module map), `record-schema.md` (every field of `segments.json`, `curated.json` and `record.json`),
`metadata-approach.md` (EBUCore, IIIF, schema.org, PREMIS, BagIt and the five layers),
`integration-dam.md` (attaching the output to a catalogue, with the UiO DAM as the worked case),
`loudness.md` and `highlights.md`. `examples/` holds the curated and programme files, report drivers
and a GPU-decode preparation script from the test cases.
