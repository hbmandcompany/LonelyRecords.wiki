# Full beats and type beats

A **full beat** is a finished instrumental, about two to three minutes long, arranged the way a type beat is built so an artist can record on it. A **type beat** is a full beat in the style of an artist ("a Lil Durk type beat"). Both come out of the Studio chat with real files you can drop into a session.

## Asking for one

| Message | What happens |
| --- | --- |
| "a full beat, dark trap, 140" | A loop is written, then arranged and rendered |
| "something I can rap on" / "an instrumental I can sing on" | Same, with the style and tempo you give or the defaults |
| "a 3 minute drill beat" | The arrangement is stretched toward three minutes |
| "a Lil Durk type beat" | The artist's style is looked up and researched first (below) |
| "turn it into a full beat" (after a loop) | The last loop is kept note for note and arranged |
| "another one" / "darker" (on a beat card) | A new beat in the same style, or a darker one at the same tempo |

## The arrangement

The loop becomes the **hook**, and the rest is built around it:

| Section | Bars | What plays |
| --- | --- | --- |
| Intro | 8 | Melody and chords, no drums |
| Hook | 8 | Everything: melody, counter-melody, chords, bass or 808, drums |
| Verse | 16 | Melody, chords, bass, drums; hat rolls become single hits and every other off-beat hat drops, leaving room for a vocal |
| Hook | 8 | Everything |
| Verse | 16 | As the first verse |
| Hook | 8 | Everything |
| Outro | 8 | Melody and chords, no drums |

- **Fills and drop-outs** lead into each hook: the drums drop for a beat or a bar, a snare or hat fill pushes into the downbeat.
- **808 slides** in trap and drill: the 808 glides between notes the way those genres do.
- The length depends on tempo: 72 bars is about 2:03 at 140 BPM and about 2:48 at 103. Ask for "3 minutes" to stretch it.

## The files

Saved in the Locker under `Typewriter/Beats/<year-month>/<name>/`:

| File | Use |
| --- | --- |
| `*.mp3` | Listen, send to an artist |
| `*.wav` | The full mix at full quality |
| `*.mid` | The whole beat as MIDI, every part on its own track, drums on General MIDI notes, chord markers |
| Stems and MIDI zip | One WAV stem and one MIDI file per part (drums, 808 or bass, chords, melody, counter), plus the arrangement map (`arrangement.json`: sections, bars, start times) |

The beat card in the chat has a player, the arrangement strip (hover a section for its bars and start time), the summary, and download buttons for each file.

**Bringing it into a DAW:** drag the stems zip contents into Logic, Ableton or FL Studio at the beat's BPM; every stem starts at bar 1, so they line up. Or import the MIDI and replace the sounds with your own instruments and drum kits. The MIDI is the most useful part: the rendered sound is Typewriter's own synthesizer, and producers usually swap in their own 808s, drums and leads.

## Type beats: "a beat like Lil Durk"

1. **The IT Library** (a wiki-style library of artists in the IT portal, built from Wikidata and MusicBrainz) finds the artist. Their listed genres give a starting blend (for example drill 0.6 + trap 0.4).
2. **Research with Kitesurf.** The first time an artist is asked for, the Mac mini reads a few public pages about their sound: their Wikipedia article, their latest albums' articles and a review. It keeps only sentences that describe the sound, **quoted word for word**, and turns them into the generator's controls: the preset mix, a tempo the sources state, hat rolls, 808s, the chord instrument, darkness and energy. Each control keeps the quotes it came from. The profile is saved, shown in IT > Library on the artist's page, and refreshed after 120 days.
3. **The Composer network writes the notes.** For a type beat it draws 32 candidates, and its best finalist wins as long as it is within 5 points of the overall best. The network is preferred because it has learned contemporary patterns.
4. The loop is arranged and rendered as above.

The notes are **original**. An artist's name sets a style; nothing of theirs is copied, and **no voice is imitated**. A tempo is only used when a source states it; nothing is made up about the artist's records.

If the artist is not in the IT Library, the chat still makes a beat from the genre words in the message.

## Good requests

```
a Lil Durk type beat
a Pop Smoke type beat, 2 minutes
a dark Future type beat at 145
a Drake type beat, more R&B
something I can rap on, Chicago drill, sliding 808s
a melodic trap beat in F# minor, sad, piano
an afrobeats instrumental I can sing on, 104
a UK drill beat, 142
a full house track, 124, deep chords
turn it into a full beat
```

## Limits worth knowing

- **No vocals.** The verses leave space for one; nothing sings or raps.
- **The sound is synthesized.** Drums, 808 and instruments come from Typewriter's own renderer, with no samples. The MIDI and stems are there so you can replace the sounds. Sample-based rendering from the label's own kits is planned: see [[Drum Programming and Samples]].
- **Loops do not glide.** 808 slides appear in full beats, not in 8-bar loops.
- **One song form.** Beats use the type-beat layout above. Songs with pre-choruses, bridges or EDM build-and-drop forms come from the songwriter in IT > Compose (see [[Music Intelligence]]).
