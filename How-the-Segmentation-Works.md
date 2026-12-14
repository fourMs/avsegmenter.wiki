The chain lives in `musiscape.tagging`, so that the same segmentation is available to musiscape on
its own:

1. PANNs posteriors every 2 s (`ambiscape.ml.tag_frames`).
2. The maximum per group of classes; choir, singing and the common instruments count as music.
3. A weighted decision with a level gate.
4. A majority filter.
5. Run-length spans.
6. A minimum duration per class.
7. Loud non-speech beside music is taken as part of the piece.
8. The pieces are snapped to musiscape's song finder.
9. Each piece's start is moved back to the first sound.

The stages, their caches and the module map are in `docs/architecture.md` in the repository.
Rerunning after a correction is cheap: the audio, the posteriors, the transcript, the proxy video,
the camera states, the person boxes and the speaker clustering are all cached, so a second pass
takes a couple of minutes and the speaker identifiers stay put.
