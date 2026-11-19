# Drum programming and samples

Drums decide the genre faster than anything else. This page covers how Typewriter programs drums, how to read and write its grids, and how the label's own drum kits and samples fit into the system.

## The grid

Typewriter's drums live on a **16-step grid** per bar (sixteenth notes in 4/4):

```
step     1 2 3 4  5 6 7 8  9 10 11 12  13 14 15 16
count    1 e + a  2 e + a  3 e  +  a   4  e  +  a
```

Each style gives every drum a **probability per step**. Each bar is drawn from those probabilities, so the pattern breathes: a kick that is 0.3 on a step plays in about one bar in three. The [[Styles Reference]] shows every style's grid.

## Signatures by genre

| Genre | Kick | Snare / clap | Hats |
| --- | --- | --- | --- |
| Trap | 1, then syncopated (the and of 2, the and of 3) | Beat 3 only (half-time) | Eighths with sixteenth fills, rolls in 35% of chances |
| Drill | 1, the last sixteenth of 2, the and of 3 | Beat 3, plus the and of 4 in 70% of bars | 3-3-2 groups (steps 1, 4, 7, 9, 12, 15) |
| Boom bap | 1, the last sixteenth of 2, the and of 3 | 2 and 4 | Eighths, heavy swing |
| Pop | 1 and 3 | 2 and 4 | Eighths |
| House, EDM, techno | Every beat (four on the floor) | Clap on 2 and 4 | Open hats on every and |
| Tech house | Every beat | Clap on 2 and 4 | Closed hats on every sixteenth |
| Afrobeats | 1, the and of 2, 3, the and of 4 | Beat 4 only | Sixteenths; rims on the 3-3-2 |
| Amapiano | 1 and 3, softer on 2 and 4 | Clap on 4 | Busy sixteenths and shakers |
| Reggaeton | Every beat | Dembow: steps 4, 7, 12, 15 | Eighths |

## Hat rolls, ghost notes, swing

- **Hat rolls (ratchets).** A hat step can become a roll of 2 to 6 hits inside one sixteenth. The `hat_rolls` setting is the chance per step: trap 0.35, drill 0.3, hyperpop 0.45, EDM 0.12. In Typewriter's scores a drum note's length stores its ratchet count.
- **Ghost notes.** Quiet extra snare or kick hits between the main ones (`ghost`): small numbers, 0.02 to 0.05, add life without clutter.
- **Swing.** Off-beat sixteenths pushed late (`swing`, with `swing_unit` setting whether eighths or sixteenths swing).
- **Velocity.** The probability grid doubles as an accent map: steps marked 1.0 play hard, steps around 0.2 play as quiet variations.
- **Verses in full beats** turn every roll into a single hit and drop every other off-beat hat in the second bar of each pair, so a rapper has room. Each hook gets a fill or a drop-out before it.

## Writing drums with the chat

```
new drums                      keep everything else, redraw the drums
more hat rolls / busier        more activity
simpler / sparser              less
half time / double time
more swing / straighter
drop the drums                 a drumless version
a drill loop with trap hats    a blend: drill and trap mixed 50/50
```

## The sounds: synthesized today

Every drum sound Typewriter makes is **synthesized**, not sampled:

- **The renderer** (full beats and songs) is an original synthesizer with no samples: kick sweeps, noise snares and claps, hats and rolls, toms, cymbals, and an 808 with glides and saturation.
- **Drum kits from the chat** ("make me a trap kit") are nine one-shots synthesized to WAV (kick, 808, snare, clap, closed hat, open hat, rim, tom, perc), with the Logic Ultrabeat settings to rebuild each one.
- **The browser player** uses its own small drum machine.

That keeps everything original and rights-free, but synthesized drums are not the sound most producers finish with. The **MIDI and stems** are there so you can put your own kit on them.

## Using your own drum kits

### Where they go

Keep drum kits and samples in **Google Drive** as the backup copy, and copy them into the **Locker** (R2) when the Studio or the Mac mini needs them:

1. Put the kits in a Drive folder, one sub-folder per kit (for example `Drum Kits/Trap Kit 1/Kicks`, `/Snares`, `/Hats`, `/808s`).
2. In **IT > Integrations > Google Workspace APIs > Google Drive into the Locker**, open the folder and press **Copy folder**. It copies every file into the Locker, by default under `Drums/<folder name>`.
3. The kits are now in the Locker for the whole team, and reachable by the Mac mini through the Worker.

Drive keeps the original; re-copy after you add kits. See [[Google Workspace]] for the setup.

### In your DAW, today

1. Ask for a full beat; download the **Stems and MIDI** zip.
2. Load your kit in a drum sampler (Logic Drum Machine Designer or Quick Sampler, Ableton Drum Rack, FL Studio FPC).
3. Import `drums.mid`. Drums are on **General MIDI notes**: kick 36, rim 37, snare 38, clap 39, closed hat 42, tom 45, open hat 46, crash 49, ride 51, perc 75 (claves). Map your samples to those notes and the pattern plays your kit.
4. Import the 808 or bass MIDI into your 808 sampler, tuned so its root matches the beat's key.

### In the renderer, next

Rendering beats with the label's own samples instead of the synthesizer is the natural next step: the renderer would load one-shots from the Locker's `Drums/` folder (matched by name: kick, snare, clap, hat, open hat, 808, perc) and trigger them from the same drum notes. It is not built yet.

### Training on drums

- The **drum groove model** (live) learned real drummers' timing and patterns from the Groove MIDI dataset (CC BY 4.0). It predicts the next sixteenth step far better than simple baselines, but is not yet used to generate the chat's drums.
- **One-shot samples teach the pattern models nothing**: a kick sample has no rhythm. They matter for the *sound* of renders, not for training. Drum *patterns* (MIDI from sessions, or the label's own drum stems, which the label-catalog retrain transcribes into kick, snare and hats) are what training needs. See [[Training Guide]].

## Rights: check your kits

Drum kits shared online (forums, Reddit, "free kits") often contain sounds taken from commercial sample packs or from records. Before a kit goes into beats the label releases, or into anything that trains a model:

- Use kits that are **royalty-free with a clear licence** (most paid packs and many producer kits are), or that the label made.
- Keep a note of where each kit came from and its licence, next to it in Drive (a `LICENSE.txt` or `SOURCE.txt` in the kit folder).
- Leave out anything without a source. The label-catalog import already skips folders named "samples", "sample pack", "Splice" and "loops" when it imports sessions for training, for this reason.

See [[Rights and Licensing]].
