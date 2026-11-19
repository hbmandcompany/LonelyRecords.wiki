# Music theory for producers

The theory that matters for rap, pop, EDM and R&B, in the terms Typewriter uses. The engine learned its harmony partly from classical textbooks, but it applies it the way modern genres do: one-chord trap loops and techno drones are not "wrong", they are the style.

## Keys and scales

A **key** is a home note (the tonic) and a scale. Typewriter writes in these **modes**:

| Mode | Steps from the tonic | Sound | Used in |
| --- | --- | --- | --- |
| Major (ionian) | 1 2 3 4 5 6 7 | Bright, resolved | Pop, dance-pop, Latin pop, afrobeats |
| Minor (aeolian) | 1 2 ♭3 4 5 ♭6 ♭7 | Dark, emotional | Almost everything: trap, drill, EDM, house, R&B |
| Dorian | 1 2 ♭3 4 5 6 ♭7 | Minor with a hopeful raised 6th | Neo-soul, lo-fi, house, R&B, boom bap |
| Phrygian | 1 ♭2 ♭3 4 5 ♭6 ♭7 | Dark and tense; the ♭2 is menacing | Trap, drill, techno |
| Harmonic minor | 1 2 ♭3 4 5 ♭6 7 | Minor with a raised 7th: exotic, "evil", classical | Drill, trap |
| Lydian | 1 2 3 ♯4 5 6 7 | Major with a floating ♯4: dreamy | Ambient, lo-fi, R&B, hyperpop |
| Mixolydian | 1 2 3 4 5 6 ♭7 | Major with a bluesy ♭7 | Pop, house, afrobeats |
| Minor pentatonic | 1 ♭3 4 5 ♭7 | Five notes, no wrong ones | Trap and hip-hop melodies |
| Blues | 1 ♭3 4 ♭5 5 ♭7 | Pentatonic with the blue note | Boom bap |

Ask for a mode by name: "C# phrygian", "Bb dorian", "E harmonic minor", "A minor pentatonic". Mood words ("dark", "sad", "bright") lean the writing; naming the mode is the sure way to get it.

**Picking a key for a beat.** For 808-driven genres the key sets where the 808 sits: around E to A is the sweet spot for a sub that is heavy but still clear. That is why F#, G, A, C, C# and D minor are Typewriter's most common trap and drill keys. For a singer, pick the key for their range first.

## Chords

A chord is built by stacking thirds from a scale note.

| Chord | Notes on C | Sound | Where |
| --- | --- | --- | --- |
| Major triad | C E G | Stable, bright | Everywhere |
| Minor triad | C E♭ G | Stable, dark | Everywhere |
| Diminished | C E♭ G♭ | Tense, unstable | Passing chords, harmonic minor |
| Augmented | C E G♯ | Suspended, odd | Rare; transitions |
| Major 7th (maj7) | C E G B | Warm, dreamy | R&B, lo-fi, house, neo-soul |
| Minor 7th (m7) | C E♭ G B♭ | Smooth, soulful | R&B, house, neo-soul, deep house |
| Dominant 7th (7) | C E G B♭ | Wants to resolve, bluesy | Pop, gospel, funk |
| Half-diminished (m7♭5) | C E♭ G♭ B♭ | Dark, jazzy | Minor ii chord in jazz and R&B |
| 9th chords | add the 9th (D) | Lush | R&B, neo-soul, deep house, amapiano |
| sus2 / sus4 | C D G / C F G | Open, unresolved | EDM, pop, ambient |

**Richness** in [[Styles Reference]] is how often the engine adds sevenths and ninths: trap 0.15 and techno 0.1 stay bare, R&B 0.75 and neo-soul 0.95 are full of colour.

**Voicing** matters as much as the chord. Typewriter voices each chord so it moves to the next by the smallest steps (voice leading by dynamic programming), which keeps pads and keys smooth. Producers do the same by hand: keep common notes, move the others by a step.

## Roman numerals

Numerals name a chord by its place in the key, so a progression works in every key. Upper case is major, lower case minor, `°` diminished.

| In C major | I | ii | iii | IV | V | vi | vii° |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chord | C | Dm | Em | F | G | Am | B° |

| In A minor | i | ii° | III | iv | v (or V) | VI | VII |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chord | Am | B° | C | Dm | Em (E) | F | G |

Inversions use figured bass: `ii6` is ii with its third in the bass, `V6/5` a seventh chord in first inversion, `V4/2` in third inversion. Secondary chords borrow another key's dominant: `V7/V` in C is D7, leading to G. Typewriter reads all of these in a request, and the bass follows the inversions.

## Progressions by genre

| Genre | Typical progressions | In A minor or C major |
| --- | --- | --- |
| Trap, drill | i – VI · i – iv · i – VI – III – VII · i – II (phrygian) · i – iv – V – i (harmonic minor) | Am – F · Am – Dm · Am – F – C – G · Am – B♭ · Am – Dm – E – Am |
| Pop | I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · IV – V – iii – vi | C – G – Am – F · Am – F – C – G · C – Am – F – G · F – G – Em – Am |
| EDM | i – VI – III – VII · VI – VII – i · i – iv – VI – V | Am – F – C – G · F – G – Am · Am – Dm – F – E |
| House, deep house | i7 – iv7 – VII7 – IIImaj7 · Imaj7 – vi7 – ii7 – V7 · i9 – iv9 | Am7 – Dm7 – G7 – Cmaj7 · Cmaj7 – Am7 – Dm7 – G7 · Am9 – Dm9 |
| R&B, neo-soul | i7 – IV7 (dorian) · ii7 – V7 – Imaj7 · i9 – IV9 | Am7 – D7 · Dm7 – G7 – Cmaj7 · Am9 – D9 |
| Techno | i alone, or i – II (phrygian) | Am, or Am – B♭ |

Every style's full pool is listed in [[Styles Reference]].

**Why some progressions feel the way they do**
- **i – VI** (Am – F): the ♭6 chord is the darkest move in minor; it is the sound of trap and drill.
- **V – i with a raised leading tone** (E – Am in harmonic minor): the strongest pull home; it sounds classical or sinister.
- **IV – iv** (F – Fm in C): borrowing the minor iv from the parallel minor gives pop its bittersweet moments.
- **i – IV** in dorian (Am – D): the major IV in a minor key is the hopeful neo-soul and house vamp.
- **♭II** (B♭ in A minor, the Neapolitan or phrygian chord): the menacing half-step above the tonic in drill and techno.

## Cadences and expectation

A **cadence** is how a phrase ends: V – I (perfect, the strongest), ending on V (half, an open question), V – vi (deceptive, a surprise), IV – I (plagal, the "amen"). Pop choruses resolve; trap loops usually do not, which is why they can repeat forever.

Typewriter's simulated listeners carry an **expectation of what chord comes next**, learned from 23,028 chord-to-chord moves in analysed repertoire. A move they expect sounds natural, a rare one surprising. In trap and drill, harmony counts for less in the evaluation, so a static loop is not punished. See [[Likeability and Monte Carlo]].

## Melody

- **Chord tones on strong beats, anything in between.** The engine's melodies are a random walk on the scale, bent toward chord tones on strong beats.
- **Phrases in a pattern**: an idea, its repeat, its repeat, then an extension. This is how most hooks are built ("a – a – a – b").
- **Range**: a hook rarely spans more than an octave; the engine's span is 10 semitones for trap, 12 for pop.
- **Repeated notes** are a feature in rap-adjacent melodies (trap's repeat setting is 0.4) and a weakness in pop.
- **Non-chord tones** give a melody life: passing tones, neighbour tones, suspensions, appoggiaturas, anticipations. You can ask for them by name: "a suspension in the melody", "end with an anticipation".

## Counter-melody

A second line that moves when the melody rests or holds. Typewriter writes it note by note with a shortest-path search: consonant with the melody on strong beats, moving by step, in contrary or oblique motion, never in parallel fifths or octaves, never above the tune. Ask for "a counter-melody". In full beats it plays in the hooks.

## Rhythm

- **The grid**: 4/4, sixteen sixteenth-notes per bar, counted "1 e + a 2 e + a 3 e + a 4 e + a".
- **Syncopation**: accents off the strong beats. Some is groove, none is stiff, too much is confusing; the likeability model scores it on an inverted U.
- **Swing**: off-beat sixteenths pushed late. Boom bap 0.26, lo-fi 0.24, neo-soul 0.2, R&B 0.12; trap, drill, EDM and pop are straight.
- **Half-time**: snare on 3 only, so the track feels half as fast as its tempo. Trap, drill, alt R&B, hyperpop, future bass, dubstep.
- **Triplets**: three in the space of two. Trap hat rolls and drill hats lean on them.
- **Polyrhythm**: two patterns that divide the bar differently (3 against 2 in afrobeats and amapiano percussion).

## Tempo and feel at a glance

| Feel | BPM | Genres |
| --- | --- | --- |
| Slow | 58–80 | Ambient, slow jams, alt R&B, trap soul, lo-fi |
| Head-nod | 82–100 | Boom bap, hip-hop, reggaeton, gangsta rap |
| Mid | 98–116 | Afrobeats, amapiano, Latin pop, pop |
| Club | 118–132 | House, deep, tech and afro house, EDM, dance-pop |
| Fast, felt half | 130–170 | Trap, drill, hyperpop, future bass, dubstep |
| Fast | 125–160 | Techno, hard techno |
