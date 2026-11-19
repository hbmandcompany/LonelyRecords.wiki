# Rap and hip-hop production

How rap beats are built, genre by genre, and how Typewriter writes each one. The engine's exact numbers (tempo ranges, drum grids, progressions) are in [[Styles Reference]]; this page explains what they mean and how producers use them.

In this wiki **trap means rap trap**, the Atlanta and gangsta-rap lineage, never EDM trap.

## What every rap beat has in common

- **The beat serves the vocal.** A rap verse is dense: many syllables, rhythmic, sitting in the midrange. The beat leaves it room: fewer melodic notes in verses, a bigger hook, nothing loud between about 1 and 4 kHz while someone is rapping.
- **4/4 time, counted in bars.** A verse is usually 16 bars, a hook 8, an intro 4 or 8. Producers think in 8-bar blocks, so a change every 8 bars keeps the listener awake.
- **The loop is the song.** Most rap instrumentals are one 2-, 4- or 8-bar idea arranged by adding and removing parts, not a chord progression that develops. Typewriter works the same way: it writes the loop, then arranges it.
- **Low end decides the genre.** An 808 (a long, tuned sub-bass hit), a sampled or played bass line, or a sub under the chords: which one, and how it moves against the kick, is most of what separates trap from boom bap from R&B.
- **Drums carry the identity.** The snare's position (2 and 4, or only 3), the hi-hat subdivision (eighths, sixteenths, triplets, rolls) and the swing tell the ear the genre within a bar.

## Half-time, explained

Trap and drill are written at a fast tempo (130 to 170 BPM) with the snare on **beat 3** only, once per bar, instead of on 2 and 4. The body hears the snare as the backbeat, so a 140 BPM trap beat *feels* like 70, while the hi-hats run at the fast tempo. That is why trap can feel slow and heavy and busy at the same time.

Typewriter marks these styles `half_time`. On a 16-step grid the trap snare is on step 9 (beat 3), not steps 5 and 13.

## Trap

| | Typewriter (`trap`) | In practice |
| --- | --- | --- |
| Tempo | 126–160 BPM, half-time | 130–170; 140–150 is the centre |
| Drums | Kick on 1 with syncopated kicks later in the bar; snare and clap on 3; hats on every eighth with sixteenth fills; hat rolls in 35% of chances | Same shape. The hats are the instrument: rolls of 1/32 notes, sixteenth triplets, pitch-bent hats, gaps |
| Bass | 808, gliding between notes in full beats | A tuned 808, often saturated so it is heard on phone speakers; glides (portamento) into the next note |
| Harmony | Minor 60%, phrygian, harmonic minor; one- and two-chord loops common; few extensions (richness 0.15) | Dark minor loops; harmonic minor for the "evil" raised 7th; phrygian for the flat-2 tension |
| Chords and melody | Plucks; melody register around C5, repeated notes common | Bells, plucks, piano, choirs, flutes, strings, synth leads; short repeated motifs |
| Form | Full beats: intro, hook, verse, hook, verse, hook, outro | The same type-beat layout |

**How to make it sound right**
- **Tune the 808 to the key** and write it as a bass line, not just a hit on the kick. Its note is usually the root of the chord, with jumps to the fifth, the octave or the flat seventh, and glides into the downbeat.
- **Kick and 808**: either they hit together (one sound, the kick for the click and the 808 for the weight) or the 808 is sidechained to the kick so they do not fight.
- **Hats**: start from straight eighths, then add rolls at the ends of phrases and before the snare, triplet bursts, and occasional open hats. Vary velocity. Typewriter's `hat_rolls` setting is exactly this: the chance that a hat step becomes a ratchet.
- **Space for the rapper**: in verses take out the counter-melody and thin the hats. Typewriter's full beats do this automatically.
- **Keys that sit well**: F#, A, C, C#, D, E, G, Bb and F minor are the engine's defaults. 808s get muddy below about E1 and lose weight above about A1, so the key sets where the 808 lives.

**Subgenres** (in the chat, "melodic trap", "plugg" or "rage" give the trap preset; write the blend, such as "70% trap 30% rnb", or save it in IT > Styles by name, to get the mix below)

| Genre | Typewriter preset | What sets it apart |
| --- | --- | --- |
| Melodic trap | trap 0.7 + R&B 0.3 | Sung or auto-tuned melodic rap, sadder harmony, guitar and piano loops, 130–160 BPM |
| Plugg | trap 0.7 + R&B 0.3 | Bright synth leads, soft pads, dreamy and often major-leaning, 140–165 BPM, simple bouncy drums |
| Rage | trap 0.7 + EDM 0.3 | Supersaw synth leads, distorted 808s, high energy, 150–170 BPM |
| Gangsta rap | hip-hop 0.6 + trap 0.4 | 85–100 BPM; the West Coast G-funk side brings synth leads and funk bass, the South brings 808s |
| Pop-rap | pop 0.5 + trap 0.5 | 85–110 BPM, major-key hooks, cleaner drums, radio structure |

## Drill

| | Typewriter (`drill`) | In practice |
| --- | --- | --- |
| Tempo | 136–146 BPM, half-time | UK drill 138–145, Brooklyn drill 140–150 |
| Drums | Kick on 1, the last sixteenth of beat 2 and the and of 3; snare on 3, plus a second snare on the and of 4 in 70% of bars; hats in a 3-3-2 pattern | The **off-grid snares** and **swung, triplet hats** are the signature; kicks slide |
| Bass | 808 with slides | Sliding 808s are the lead instrument as much as the bass: long glides between octaves and fifths |
| Harmony | Minor 60%, harmonic minor 20%, phrygian 20%; very bare chords (richness 0.1) | Dark, cinematic minor; choirs, strings, piano, bells; often one or two chords |
| Form | Full beats with sliding 808s | Same layout; intros are often just the melody and a vocal tag |

**How to make it sound right**
- **The hat pattern** groups sixteenths as 3 + 3 + 2 (hits on steps 1, 4, 7, 9, 12, 15 in Typewriter's grid), which feels like a triplet swing even when it is on the straight grid.
- **Snares off the grid**: one on beat 3, and a second one late in the bar (Typewriter puts it on the and of 4, in 70% of bars). Moving that second snare around is how drill beats vary.
- **808 slides**: glide up or down an octave or a fifth into the next note, often at the end of every bar or two.
- **Melody**: harmonic minor is common because of its raised seventh and the minor-second to augmented-second line it allows.

**Subgenres**

| Genre | Preset | Notes |
| --- | --- | --- |
| UK drill | drill | 138–145 BPM; the sound that defined modern drill: sliding 808s, off-grid snares, dark piano and strings |
| Brooklyn drill | drill | 140–150 BPM; UK drill production under New York rap |
| Chicago drill | drill 0.6 + trap 0.4 | The original early-2010s sound; listed at 60–72 BPM half-time (counted at double, 120–144). Closer to trap: heavier 808s, simpler hats |

## Hip-hop

| | Typewriter (`hiphop`) | In practice |
| --- | --- | --- |
| Tempo | 82–100 BPM, slight swing (0.08) | 85–100 |
| Drums | Kick on 1, often on the and of 2 and the and of 3; snare on 2 and 4; hats on eighths; light rolls | Backbeat on 2 and 4; kicks shape the bounce |
| Bass | 808 | 808 or a sampled bass |
| Harmony | Minor 60%, dorian 20%, minor pentatonic | Minor and dorian loops, soul and jazz samples |

A middle ground between boom bap and trap, and the default for "rap" that is not trap: modern hip-hop with 808s at a head-nod tempo.

## Boom bap

| | Typewriter (`boombap`) | In practice |
| --- | --- | --- |
| Tempo | 82–98 BPM, heavy swing (0.26) | 84–96 |
| Drums | Kick on 1, the last sixteenth of beat 2 and the and of 3; snare on 2 and 4; eighth-note hats; open hat accents | Punchy sampled kick and snare, swung, often from breakbeats |
| Bass | A moving bass line | Sampled or upright bass, or a filtered sample's low end |
| Harmony | Minor, dorian 25%, blues 10%; richer chords (0.55) | Chopped soul, jazz and funk samples; seventh and ninth chords |
| Chords | Keys | Sample chops, Rhodes, horns, vinyl texture |

**How to make it sound right**
- **Swing** is everything: the sixteenths are pushed late, the way the MPC and SP-1200 swing settings did it. Typewriter's 0.26 is a heavy swing; 0.15–0.2 is lighter.
- **Drums sit loud and dry**, with the snare cracking on 2 and 4.
- **The sample**: real boom bap chops a record. Typewriter writes original chords and melodies in that harmonic language instead; for samples, the rights rules in [[Rights and Licensing]] apply.

## Lo-fi hip-hop

| | Typewriter (`lofi`) | In practice |
| --- | --- | --- |
| Tempo | 68–90 BPM, swing 0.24 | 68–90 |
| Drums | Kick, snare on 2 and 4, soft hats | Soft, dusty, lazy; often slightly off the grid |
| Bass | Sub | Soft sub or a muted bass |
| Harmony | Minor, dorian, major 30%, lydian; very rich chords (0.85) | Jazz chords: major and minor sevenths and ninths, ii–V movement |
| Chords | Keys | Rhodes, piano, guitar; tape wobble, vinyl crackle, low-pass filtering |

Calm and nostalgic. Ask for "lofi" or "lo-fi hip hop".

## Writing a type beat that works

1. **Pick the lane**: trap, drill, melodic trap, boom bap. Each has a tempo and a drum signature; get those right first.
2. **Write the hook loop**: one strong melodic idea, 2 to 8 bars, over one to four chords. In the chat: "a dark trap loop in C# minor, 142".
3. **Iterate on the loop**: "new melody", "darker", "more hat rolls", "add a counter-melody".
4. **Turn it into a full beat**: verses thinned, fills into the hooks, 808 slides in trap and drill.
5. **Finish in the DAW**: swap in your own drum kit and 808, add risers or reverse cymbals into the hooks, tag it, mix it. The stems and per-part MIDI are there for this.
6. **Name it like a type beat**: "<Artist> type beat - <title>", with the BPM and key in the description. Typewriter's beat card shows both.

## Mixing notes for rap beats

- Keep the **low end mono** below about 120 Hz, and let only one thing own the sub at a time (808 or kick).
- **Saturate the 808** so its harmonics carry on small speakers.
- **High-pass everything else**: melodies, pads and percussion rarely need anything below 150–200 Hz.
- Leave **headroom for the vocal**: a beat mastered to the limit leaves the artist nowhere to sit. Deliver an unmastered mix with peaks around −6 dBFS and the stems.
- Check on **phone speakers and earbuds**: most rap is heard there first.
