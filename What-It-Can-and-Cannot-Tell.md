| Question | Answer | Reliability on the two test recordings |
|---|---|---|
| Music, talk, applause, silence | yes | all nine acts of a concert; the four parts of a 3 h 24 min defence within a minute or two of hand-cut reference recordings |
| Which piece, who performs | from the spoken introductions aligned with the programme | 9 of 9 on the concert, including two cancelled acts and a reordered programme |
| Who is speaking | diarization, roles suggested, names from `curated.json` | four voices in the defence; short interjections merge into the nearest voice |
| How many on stage | detector and camera framings | exact for soloists, a duo and a five-piece band; a 17-voice choir under-counted (7); 1, 1, 2, 2 for the defence |
| Instruments, genre | AudioSet tags | dominant instruments reliable; bass guitar against double bass weak; genre tags coarse |
| Copyright | fingerprints and the programme | live performances do not match released recordings; the works list decides; rights status is curated |

Speaker identifiers come from the clustering of one run, so the names belong in `curated.json`,
checked against the transcript and the first appearance. A count of voices that does not match the
people in the room means the clustering folded two voices together or split one; `--speakers N`
fixes the number.
