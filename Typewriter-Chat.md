# The Typewriter chat

Every Studio page has a chat dock (bottom right, or full screen on a phone). Type what you want in plain words. The chat writes **loops**, **full beats**, **type beats**, **lyrics**, **synth patches** and **drum kits**, changes what it just made, and talks about music.

The website reads each message into precise actions **without a language model** (`lib/typewriter/brief.ts`), so "8 bars of dark R&B at 80 in F# minor" always means exactly that. The Mac mini does the writing and reports as it goes: you see the stage it is on and the words as they are written, then the finished cards.

## Loops

A loop is a short idea, 8 bars by default, with chords, melody, bass and drums (and a counter-melody when asked).

```
8 bars in F# minor at 88, moody R&B
a trap loop in C minor, 140
dark drill loop, 16 bars
house groove at 124 with jazzy chords
amapiano loop in A minor
a loop that's 70% trap and 30% EDM
60% pop 40% hyperpop, 150
afrobeats meets R&B, 104
```

What the reader picks up from a message:

| You say | It sets |
| --- | --- |
| A style or genre: "trap", "drill", "pop", "edm", "house", "techno", "afrobeats", "amapiano", "neo-soul" and the others in [[Styles Reference]] | The preset |
| "rap", "gangsta rap" | Trap (rap trap, not EDM trap) |
| A subgenre: "future bass", "dubstep", "big room", "garage", "melodic techno", "chillhop", "old school", "slow jam" | The nearest preset (EDM, EDM, EDM, house, techno, lo-fi, boom bap, R&B). For the subgenre's exact blend, write it or save it in IT > Styles; see [[Genre Ontology]] |
| A mix: "70% trap 30% edm" (the percentage **before** each style), "trap x pop", "R&B with drill drums", "afrobeats meets R&B" (these three are 50/50), or a blend saved in IT > Styles by name | A blend |
| A key: "F# minor", "Bb dorian", "in the key of C", "E harmonic minor", "A minor pentatonic" | Tonic and mode |
| A tempo: "at 140", "88 bpm", "around 90" | BPM |
| A length: "8 bars", "16 bars", "four bars" | Bars |
| Mood words: "dark", "moody", "sad", "haunting", "bright", "happy", "uplifting", "summer" and so on | The feel (darkness, energy). They lean the writing but do not force a scale: say "minor" or name the key ("C minor") to be sure. A tonic with a dark word ("dark, in C") becomes C minor |
| Book terms: "end on a deceptive cadence", "with a Neapolitan", "a suspension in the melody", "second species counter-melody" | Harmony and counterpoint devices by name |

When something is not said, the style's defaults fill it in: its tempo range, its usual keys and modes.

## Changing what it just made

Follow-ups apply to the last loop. Voices you did not ask to change are kept **note for note**.

```
darker
brighter / happier / sadder
faster / slower / double time / half time
busier / simpler / sparser
new melody
new drums / new chords / new bass line
add a counter-melody
drop the drums / without the bass
up a fifth / down a semitone / an octave lower / transpose it up 3
more swing / straighter
same but in A minor
another one / try again / something else
```

Opinions are understood as opinions, not requests: "I love the hook" or "the drums are too loud" do not throw the loop away.

## Full beats and type beats

```
a Lil Durk type beat
make me a Pop Smoke type beat
a full beat, dark trap, 140
something I can rap on
an instrumental I can sing on, R&B, 70
a 3 minute drill beat
turn it into a full beat          (after a loop)
```

A full beat arranges a loop into a whole instrumental (about two to three minutes) and renders it. You get an MP3 to play, a WAV, a MIDI file and a zip of stems and per-part MIDI. Details: [[Full Beats and Type Beats]].

A message that says "loop" or a number of bars stays a loop.

## Lyrics

```
write a hook about leaving the city
16 bars about growing up on the east side, over this beat
a chorus and two verses about a summer love
ad-libs for this
```

Lyrics are written by the local language model on the Mac mini. When you ask for lyrics with a loop, the writer is given the loop's key, tempo and how many melody notes each phrase has, so the words fit the music.

## Synth patches

```
a patch for a dark pluck
an Omnisphere pad that sounds like a cold morning
a Massive X bass for drill
```

Typewriter searches synth settings, renders each candidate, measures its timbre (brightness, attack, sustain, movement, width, drive) and keeps the one closest to what you asked for. You get a **dial-in sheet** for Omnisphere, Massive X or any subtractive synth. It does not write those instruments' own preset files.

## Drum kits

```
a drum kit for trap
make me a kit with a hard 808
```

Nine drums synthesized to WAV one-shots (kick, 808, snare, clap, closed hat, open hat, rim, tom, perc), with the Logic Ultrabeat settings that rebuild each sound. The sounds are synthesized, not taken from sample packs. For using the label's own sample kits, see [[Drum Programming and Samples]].

## Asking questions

```
what can you make for me?
why does this progression sound sad?
how is a suspension prepared?
what makes drill hats different from trap hats?
```

The chat answers from its notes on what it can do and from the books in its library (Tonal Harmony, A Geometry of Music and an analysis text). When it quotes a book it names the chapter. When a question is really a request ("can you make me something like that but faster?"), the model hands back a `MAKE:` line and the worker makes it.

## What a loop card shows

- A player (the browser plays the loop with its own synth and drum machine).
- The piano roll of every voice.
- **Likeability**: a score from 2,000 simulated listeners, with a range, the share who liked it and the reasons. It is a model of taste, not a measurement of real audiences. See [[Likeability and Monte Carlo]].
- A **Network** badge when the Composer network wrote the winning take (rather than the theory engine).
- Downloads: MIDI, WAV, and a **Logic Pro Scripter** script that plays a voice in time with your project.
- Thumbs up and down. They are kept and used to refit the house taste weights.

## Tips

- Say the genre first, then the details: "drill, 142, C# minor, dark, 8 bars".
- For a beat to rap on, ask for a full beat or a type beat. Verses come out thinned so there is room for the vocal.
- To build a beat step by step: ask for a loop, change it until the hook is right ("new melody", "darker", "more swing"), then say "turn it into a full beat". The loop is kept as it is.
- Blends are where new sounds come from: "afrobeats x drill", "amapiano with trap hats", "60% pop 40% hyperpop". Put the percentage before each style: "60% pop 40% hyperpop" works, "pop 60 hyperpop 40" is read as plain pop.
