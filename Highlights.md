`avsegmenter highlights` makes a video of one to two minutes of excerpts from a concert, and every
step leaves a file a person can edit before the next:

```bash
avsegmenter highlights analysis --pieces pieces.json --programme acts.json
```

1. Name the pieces by hand, or from files cut out of the recording (`avsegmenter.clips`, `--clips`).
2. Let the tool propose the spans (`--choose-only`).
3. Check every span (`--check`), which draws a contact sheet of each and looks for black picture;
   then look at each sheet, and listen to the soloists' excerpts.
4. Edit `highlights.json` by hand and set `"edited": true`, so that a rerun keeps the choices.
5. Render (`--render-only`), and number every render (`-v1`, `-v2`, ...), keeping each until the
   next is approved.
6. Conform the windows from the camera cards when they are richer than the stream, up to 4K
   (`avsegmenter.conform`).

A soloist the programme does not name gets no caption: the excerpt is dropped or used without a
name, never with a guess. The whole
procedure is in `docs/highlights.md` in the repository.
