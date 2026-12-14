Concerts have talk in them and lectures have music in them, so nothing is gated by the profile.
Every recording is described in the same hierarchy:

- Parts: the acts of an event, such as the halves around a concert's interval or the four parts of
  a defence.
- Pieces: the music segments.
- Speaker turns: from diarization, whenever there are five minutes of talk.
- Segments: the raw classes (music, talk, applause, silence, other).

A concert without an interval is one part with its pieces and the host's turns; a defence is four
parts with any demonstrations as pieces; a lecture-recital alternates turns and pieces inside one
part.

## Where a part begins

Parts are cut:

- at long silences (breaks);
- at applause that is followed by talk;
- where a voice arrives that then holds the floor. The part begins with that voice's first exchange,
  the greeting and the microphone check, not with the first minutes it holds alone;
- at the title cards on the projection, where the slides have been read (`--slides`, optional,
  needs easyocr). A card is the surest boundary there is: it changes when the act changes, and while
  it is up the act is running, so a change of voice inside its span does not cut.

Where an act in the running order still has no part, because the hall dimmed the screen for a
performance, the transcript is asked when the host announced it, and the part it falls inside is cut
there: sound, sight and the running order each cover what the others miss.

Where a running order is given, the number of acts in it is the number of parts to look for. A
recording that comes out short is split again at the applause inside its longest parts, strongest
burst first. That is what a mixed event needs, where a contribution is applauded and a performance
follows rather than a speech, and it leaves a concert alone, since there the pieces carry the
structure and the parts are the halves around the interval.

## People on stage

People on stage are counted per still camera framing (MGT `camera_motion` and `performer_count`):
the widest framing for a piece, the typical one for a talk part. The audience filter is on when the
detections show a raised stage.

## Naming the acts

Programme acts go to pieces when music dominates and to parts otherwise, matched either way on the
names heard in the introductions, with thank-yous ignored: the transcript around a part boundary
says which act was announced there.

- People match on a surname, and a long title only as a phrase.
- A name two acts share names neither.
- A chair reading out the whole committee names no act. The part takes its place in the running
  order unless one name follows a hand-over cue such as "I now call upon".

Events run in a different order from their announcements often enough that the words in the room
are the better witness, and a part where no name was heard keeps a generic title rather than
borrowing one. Where there is no transcript, parts fall back to the running order. Acts that were
never announced are reported.
