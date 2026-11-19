# Styles reference

Typewriter has **23 built-in styles**. Every loop, full beat and type beat starts from one of them, or from a blend of several. This page is generated from `typewriter/music/styles.py` in the Typewriter repository, so the numbers are the ones the engine actually uses.

How to read the drum grids: one row per drum, sixteen steps per bar (sixteenth notes; `1 e + a` is one beat). Each cell is the **probability** that the drum plays on that step in a given bar, shown as `X` (0.8 or more, almost always), `x` (0.45 to 0.8, often), `o` (0.2 to 0.45, sometimes), `·` (under 0.2, an occasional ghost or variation) and `-` (never). A grid of probabilities rather than a fixed pattern is why two loops in the same style never have identical drums.

Other fields:

- **Tempo**: the BPM range a request without a tempo is drawn from. Ask for any tempo you like; the range is only the default.
- **Half-time**: the snare lands on beat 3 instead of 2 and 4, so a 140 BPM trap beat feels like 70.
- **Swing**: how far the off-beat sixteenths are pushed late (0 is straight, 0.26 is a heavy boom-bap shuffle).
- **Hat rolls**: the chance that hi-hat steps turn into ratchets (rolls of 2 to 6 hits inside a step), the signature of trap and drill.
- **Richness**: how often chords get sevenths, ninths and extensions (0.1 is bare triads, 0.95 is neo-soul colour).
- **Modes**: the scales a loop is written in, with the share of loops that get each one.
- **Bass** and **chords**: the instrument roles the style writes.
- **Keys**: the keys drawn when a request does not name one.

## At a glance

| Style | Ask for it as | Tempo | Half-time | Swing | Hat rolls | Bass | Chords | Most common mode |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Trap | `trap`, `rap`, `gangstarap` | 126–160 | yes | 0 | 0.35 | 808 | pluck | minor |
| Drill | `drill` | 136–146 | yes | 0 | 0.3 | 808 | pluck | minor |
| Hip-hop | `hiphop` | 82–100 | no | 0.08 | 0.1 | 808 | keys | minor |
| Boom bap | `boombap` | 82–98 | no | 0.26 | 0 | groove | keys | minor |
| Lo-fi | `lofi` | 68–90 | no | 0.24 | 0 | sub | keys | minor |
| Pop | `pop` | 92–126 | no | 0 | 0 | groove | keys | major |
| Dance-pop | `dancepop`, `electropop`, `electronicpop` | 115–128 | no | 0 | 0 | house | stabs | major |
| Synth-pop | `synthpop`, `synthwave` | 100–124 | no | 0 | 0 | groove | pluck | major |
| Hyperpop | `hyperpop` | 140–180 | yes | 0 | 0.45 | 808 | pluck | major |
| Latin pop | `latinpop` | 90–108 | no | 0 | 0 | groove | keys | major |
| EDM | `edm`, `electronic`, `dance` | 124–132 | no | 0 | 0.12 | house | stabs | minor |
| House | `house` | 118–128 | no | 0 | 0 | house | stabs | minor |
| Deep house | `deephouse` | 118–124 | no | 0.06 | 0 | house | keys | minor |
| Tech house | `techhouse` | 124–128 | no | 0 | 0 | house | stabs | minor |
| Afro house | `afrohouse`, `gqom` | 118–124 | no | 0.05 | 0 | house | pluck | minor |
| Techno | `techno` | 126–140 | no | 0 | 0 | sub | stabs | minor |
| R&B | `rnb`, `randb` | 64–96 | no | 0.12 | 0 | sub | keys | minor |
| Alternative R&B | `altrnb`, `altrandb`, `alternativerandb`, `alternativernb`, `pbrandb` | 60–92 | yes | 0 | 0.15 | sub | pad | minor |
| Neo-soul | `neosoul`, `soul` | 66–92 | no | 0.2 | 0 | groove | keys | dorian |
| Afrobeats | `afrobeats`, `afropop`, `afrobeat` | 98–116 | no | 0 | 0 | groove | pluck | minor |
| Amapiano | `amapiano` | 108–115 | no | 0.04 | 0 | 808 | keys | minor |
| Reggaeton | `reggaeton`, `reggaetón`, `dembow` | 88–100 | no | 0 | 0 | sub | pluck | minor |
| Ambient | `ambient` | 58–84 | no | 0 | 0 | sub | pad | minor |

Words like "rap" and "gangsta rap" mean the **trap** style: rap trap in the gangsta-rap lineage, never EDM trap.

## Rap and hip-hop

### Trap (`trap`)

- **Tempo:** 126–160 BPM (half-time feel)
- **Swing:** 0 (straight)
- **Modes:** minor 60%, phrygian 15%, harmonic minor 15%, dorian 5%, minor pentatonic 5%
- **Richness:** 0.15 · **chords per bar:** 1 · **melody density:** 0.42 · **syncopation:** 0.55
- **Bass:** 808: long tuned sub-bass notes, glides in full beats
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0.35 · **ghost notes:** 0.03 · **repeated notes in the melody:** 0.4
- **Melody register:** around MIDI note 72 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - o - - - x · - o - ·
snare       - - - - - - - - X - - - - - - -
clap        - - - - - - - - x - - - - - - -
hat         X · X · X · X o X · X o X · X o
open_hat    - - - - - - · - - - - - - - · -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+12 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *phrygian*: i – II · i – II – vii – i · i – vii – II – i · i – iv – II – i
- *harmonic minor*: i – iv – V – i · i – VI – V – V · i – V · iv – V – i – i · i – ii° – V7 – i

### Drill (`drill`)

- **Tempo:** 136–146 BPM (half-time feel)
- **Swing:** 0 (straight)
- **Modes:** minor 60%, harmonic minor 20%, phrygian 20%
- **Richness:** 0.1 · **chords per bar:** 1 · **melody density:** 0.4 · **syncopation:** 0.6
- **Bass:** 808: long tuned sub-bass notes, glides in full beats
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0.3 · **ghost notes:** 0.05 · **repeated notes in the melody:** 0.35
- **Melody register:** around MIDI note 72 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - - X - - x - - - - o
snare       - - - - - - - - X - - - - - x -
hat         X - - X - - X - X - - X - - X -
open_hat    - - - - - · - - - - - - - · - -
perc        - - · - - - - - - - · - - - - -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI · i – VI – v – VI · i – iv · i – VII – VI – V · i – VI – III – VII · i – II · iv – i – V – i
- *phrygian*: i – II · i – II – vii – i · i – vii – II – i · i – iv – II – i
- *harmonic minor*: i – iv – V – i · i – VI – V – V · i – V · iv – V – i – i · i – ii° – V7 – i

### Hip-hop (`hiphop`)

- **Tempo:** 82–100 BPM
- **Swing:** 0.08
- **Modes:** minor 60%, dorian 20%, major 10%, minor pentatonic 10%
- **Richness:** 0.35 · **chords per bar:** 1 · **melody density:** 0.42 · **syncopation:** 0.5
- **Bass:** 808: long tuned sub-bass notes, glides in full beats
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0.1 · **ghost notes:** 0.08 · **repeated notes in the melody:** 0.35
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - o - - x - - o x - - - o -
snare       - - - - X - - - - - - - X - - -
hat         X o X o X o X o X o X o X o X o
open_hat    - - - - - - - · - - - - - - - ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+6 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Boom bap (`boombap`)

- **Tempo:** 82–98 BPM
- **Swing:** 0.26
- **Modes:** minor 55%, dorian 25%, major 10%, blues 10%
- **Richness:** 0.55 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.5
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.22 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 67 (span 12 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - - x - o X - - - - o
snare       - - - - X - - - - - - - X - - -
hat         X · X · X · X · X · X · X · X o
open_hat    - - - - - - · - - - - - - - · -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · i – VI – III – VII · i – VII – VI – VII (+6 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Lo-fi (`lofi`)

- **Tempo:** 68–90 BPM
- **Swing:** 0.24
- **Modes:** minor 35%, major 30%, dorian 25%, lydian 10%
- **Richness:** 0.85 · **chords per bar:** 1 · **melody density:** 0.4 · **syncopation:** 0.4
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.12 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 67 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - - o - - X - - - - ·
snare       - - - - X - - - - - - - X - - -
hat         X · X · X · X · X · X · X · X ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7

## Pop

### Pop (`pop`)

- **Tempo:** 92–126 BPM
- **Swing:** 0 (straight)
- **Modes:** major 50%, minor 40%, mixolydian 5%, dorian 5%
- **Richness:** 0.3 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.4
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.05 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 12 semitones)
- **Default keys:** C major, G major, D major, A minor, E minor, F major, Bb major, D minor, B minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - o - X - o - - - - ·
snare       - - - - X - - - - - - - X - - -
hat         X - X · X - X · X - X · X - X o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+9 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+2 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

### Dance-pop (`dancepop`)

- **Tempo:** 115–128 BPM
- **Swing:** 0 (straight)
- **Modes:** major 45%, minor 45%, mixolydian 5%, dorian 5%
- **Richness:** 0.25 · **chords per bar:** 1 · **melody density:** 0.55 · **syncopation:** 0.45
- **Bass:** house: off-beat or rolling club bass
- **Chords:** stabs (short chord hits on the groove)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.2
- **Melody register:** around MIDI note 72 (span 12 semitones)
- **Default keys:** A minor, C major, G major, F minor, D minor, E minor, F major, B minor, C# minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
hat         x o X o x o X o x o X o x o X o
open_hat    - - x - - - x - - - x - - - x -
crash       o - - - - - - - - - - - - - - -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+9 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+2 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

### Synth-pop (`synthpop`)

- **Tempo:** 100–124 BPM
- **Swing:** 0 (straight)
- **Modes:** major 45%, minor 45%, dorian 10%
- **Richness:** 0.25 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.35
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.2
- **Melody register:** around MIDI note 71 (span 12 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - o - X - o - - - - -
snare       - - - - X - - - - - - - X - - -
hat         X - X - X - X - X - X - X - X o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+9 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+2 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Hyperpop (`hyperpop`)

- **Tempo:** 140–180 BPM (half-time feel)
- **Swing:** 0 (straight)
- **Modes:** major 50%, minor 40%, lydian 10%
- **Richness:** 0.2 · **chords per bar:** 1 · **melody density:** 0.6 · **syncopation:** 0.55
- **Bass:** 808: long tuned sub-bass notes, glides in full beats
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0.45 · **ghost notes:** 0.05 · **repeated notes in the melody:** 0.3
- **Melody register:** around MIDI note 76 (span 14 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - o - - x - - o x - - o - o
snare       - - - - - - - - X - - - - - - o
clap        - - - - - - - - x - - - - - - -
hat         X o X o X o X o X o X o X o X x
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+9 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+3 more)
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7

### Latin pop (`latinpop`)

- **Tempo:** 90–108 BPM
- **Swing:** 0 (straight)
- **Modes:** major 50%, minor 50%
- **Richness:** 0.3 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.5
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.03 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 11 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
snare       - - - x - - x - - - - x - - x -
hat         X - X - X - X - X - X - X - X o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+9 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+2 more)

## EDM and dance

### EDM (`edm`)

- **Tempo:** 124–132 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 55%, major 30%, dorian 10%, mixolydian 5%
- **Richness:** 0.25 · **chords per bar:** 1 · **melody density:** 0.55 · **syncopation:** 0.5
- **Bass:** house: off-beat or rolling club bass
- **Chords:** stabs (short chord hits on the groove)
- **Hat rolls:** 0.12 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.2
- **Melody register:** around MIDI note 74 (span 12 semitones)
- **Default keys:** A minor, F minor, G minor, C minor, D minor, E minor, F# minor, C major, G major

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
snare       - - - - o - - - - - - - o - · o
hat         - - x - - - x - - - x - - - x o
open_hat    - - X - - - X - - - X - - - X -
perc        - · - o - · - o - · - o - · - o
crash       o - - - - - - - - - - - - - - -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+11 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+3 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

### House (`house`)

- **Tempo:** 118–128 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 50%, dorian 20%, major 20%, mixolydian 10%
- **Richness:** 0.6 · **chords per bar:** 1 · **melody density:** 0.45 · **syncopation:** 0.55
- **Bass:** house: off-beat or rolling club bass
- **Chords:** stabs (short chord hits on the groove)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
hat         - · x · - · x o - · x · - · x o
open_hat    - - X - - - X - - - X - - - X -
perc        - - - o - - - · - · - o - - - ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · i – VI – III – VII · i – VII – VI – VII (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

### Deep house (`deephouse`)

- **Tempo:** 118–124 BPM
- **Swing:** 0.06
- **Modes:** minor 55%, dorian 30%, major 15%
- **Richness:** 0.75 · **chords per bar:** 1 · **melody density:** 0.4 · **syncopation:** 0.5
- **Bass:** house: off-beat or rolling club bass
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
hat         - o x o - o x o - o x o - o x o
open_hat    - - X - - - X - - - X - - - X -
perc        - - - · - - · - - · - - - - · ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Tech house (`techhouse`)

- **Tempo:** 124–128 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 50%, dorian 30%, phrygian 20%
- **Richness:** 0.2 · **chords per bar:** 0.5 · **melody density:** 0.35 · **syncopation:** 0.6
- **Bass:** house: off-beat or rolling club bass
- **Chords:** stabs (short chord hits on the groove)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.35
- **Melody register:** around MIDI note 69 (span 8 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
hat         o x o x o x o x o x o x o x o x
open_hat    - - X - - - X - - - X - - - X -
perc        - - o x - o - x - - o o - x - o
rim         - o - - - - - o - o - - - - o -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i · i – i – i – VII · i – iv · i7 – i7 – iv7 – i7
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *phrygian*: i – II · i – II – vii – i · i – vii – II – i · i – iv – II – i

### Afro house (`afrohouse`)

- **Tempo:** 118–124 BPM
- **Swing:** 0.05
- **Modes:** minor 60%, dorian 30%, major 10%
- **Richness:** 0.45 · **chords per bar:** 1 · **melody density:** 0.4 · **syncopation:** 0.6
- **Bass:** house: off-beat or rolling club bass
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0 · **ghost notes:** 0.03 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - X - - - - - - - X - - -
hat         x x x x x x x x x x x x x x x x
tom         - - - o - - x - - o - - x - - o
perc        - o - - x - - o - - x - - o - -
rim         - - x - - - - x - - x - - - - o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 (+2 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Techno (`techno`)

- **Tempo:** 126–140 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 50%, phrygian 30%, dorian 20%
- **Richness:** 0.1 · **chords per bar:** 0.25 · **melody density:** 0.25 · **syncopation:** 0.45
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** stabs (short chord hits on the groove)
- **Hat rolls:** 0 · **ghost notes:** 0 · **repeated notes in the melody:** 0.5
- **Melody register:** around MIDI note 67 (span 7 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
clap        - - - - x - - - - - - - x - - -
hat         x x o x x x o x x x o x x x o x
open_hat    - - X - - - X - - - X - - - X -
perc        - - - o - - o - - o - - - - o o
ride        o - o - o - o - o - o - o - o -
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i · i – II · i – VII · i – i – VI – VII
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *phrygian*: i – II · i – II – vii – i · i – vii – II – i · i – iv – II – i

## R&B and soul

### R&B (`rnb`)

- **Tempo:** 64–96 BPM
- **Swing:** 0.12
- **Modes:** minor 50%, dorian 20%, major 15%, harmonic minor 5%, lydian 4%, phrygian 3%, mixolydian 3%
- **Richness:** 0.75 · **chords per bar:** 1 · **melody density:** 0.55 · **syncopation:** 0.5
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.18 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 69 (span 12 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - - o - - X - - - o -
snare       - - - - X - - - - - - - X - - -
hat         X o X o X o X o X o X o X o X o
open_hat    - - - - - - - - - - - - - - o -
perc        - - - · - - · - - · - - - · - ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+12 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii (+4 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *phrygian*: i – II · i – II – vii – i · i – vii – II – i · i – iv – II – i
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV
- *harmonic minor*: i – iv – V – i · i – VI – V – V · i – V · iv – V – i – i · i – ii° – V7 – i

### Alternative R&B (`altrnb`)

- **Tempo:** 60–92 BPM (half-time feel)
- **Swing:** 0 (straight)
- **Modes:** minor 50%, dorian 25%, major 15%, lydian 10%
- **Richness:** 0.75 · **chords per bar:** 1 · **melody density:** 0.35 · **syncopation:** 0.5
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** pads (long sustained chords)
- **Hat rolls:** 0.15 · **ghost notes:** 0.04 · **repeated notes in the melody:** 0.2
- **Melody register:** around MIDI note 69 (span 12 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - - - - o - - x - - - - -
snare       - - - - - - - - X - - - - - - -
hat         X - x - X - x o X - x - X - x o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7

### Neo-soul (`neosoul`)

- **Tempo:** 66–92 BPM
- **Swing:** 0.2
- **Modes:** dorian 35%, minor 30%, major 20%, lydian 8%, mixolydian 7%
- **Richness:** 0.95 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.6
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.3 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 67 (span 14 semitones)
- **Default keys:** Eb minor, F minor, Bb minor, C minor, Ab major, Db major, G minor, D minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - o - - - o - - x o - - - ·
snare       - - - - X - - - - - - - X - - -
rim         - - - - · - - - - - - - · - - -
hat         X o X o X o X o X o X o X o X o
perc        - - - · - - · - - · - - - · - ·
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

## African and Latin

### Afrobeats (`afrobeats`)

- **Tempo:** 98–116 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 40%, major 35%, dorian 15%, mixolydian 10%
- **Richness:** 0.45 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.65
- **Bass:** groove: a moving, rhythmic bass line
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0 · **ghost notes:** 0.08 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - o - - x - x - - o - - x -
snare       - - - - - - - - - - - - X - - -
rim         o - - X - - X - - - X - o - - -
hat         X x X x X x X x X x X x X x X x
perc        - - o - - o - - - o - - - o - o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+6 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+5 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *mixolydian*: I – VII – IV – I · I – VII · I – v – IV – I · I7 – IV7 · I – IV – VII – IV

### Amapiano (`amapiano`)

- **Tempo:** 108–115 BPM
- **Swing:** 0.04
- **Modes:** minor 40%, dorian 30%, major 30%
- **Richness:** 0.7 · **chords per bar:** 1 · **melody density:** 0.35 · **syncopation:** 0.6
- **Bass:** 808: long tuned sub-bass notes, glides in full beats
- **Chords:** keys (piano, Rhodes-style chords)
- **Hat rolls:** 0 · **ghost notes:** 0.03 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - o - - - X - - - o - - -
clap        - - - - - - - - - - - - X - - -
hat         X x X x X x X x X x X x X x X x
rim         - - x - - - - x - - x - - - - x
perc        - - - - - - o - - - - - - - o o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · iv9 – v7 – i9 – i9 · i9 – IIImaj7 – VImaj7 – V7 (+4 more)
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · IVmaj7 – V7 – iii7 – vi7 · Imaj7 – iii7 – IVmaj7 – iv6 · ii9 – V13 – Imaj9 – V7/ii · IVmaj7 – iv6 – iii7 – V7/ii
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

### Reggaeton (`reggaeton`)

- **Tempo:** 88–100 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 60%, major 30%, dorian 10%
- **Richness:** 0.25 · **chords per bar:** 1 · **melody density:** 0.5 · **syncopation:** 0.5
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** plucks (short melodic hits)
- **Hat rolls:** 0 · **ghost notes:** 0.02 · **repeated notes in the melody:** 0.3
- **Melody register:** around MIDI note 70 (span 10 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums:

```
            1 e + a 2 e + a 3 e + a 4 e + a
kick        X - - - X - - - X - - - X - - -
snare       - - - X - - X - - - - X - - X -
hat         X - x - X - x - X - x - X - x -
perc        - - - - - - - - - - o - - - - o
```

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i – VI – III – VII · i – VII – VI – VII · i – iv – VI – V · i – VI – iv – V · i – III – VII – iv · VI – VII – i – i · i – v – VI – iv · i – VII – VI – V (+10 more)
- *major*: I – V – vi – IV · vi – IV – I – V · I – vi – IV – V · I – IV – vi – V · IV – V – iii – vi · I – iii – IV – iv · IV – I – V – vi · vi – V – IV – V (+2 more)
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7

## Atmospheric

### Ambient (`ambient`)

- **Tempo:** 58–84 BPM
- **Swing:** 0 (straight)
- **Modes:** minor 30%, lydian 25%, major 25%, dorian 20%
- **Richness:** 0.9 · **chords per bar:** 0.5 · **melody density:** 0.25 · **syncopation:** 0.2
- **Bass:** sub: a pure low sine-like bass under the chords
- **Chords:** pads (long sustained chords)
- **Hat rolls:** 0 · **ghost notes:** 0 · **repeated notes in the melody:** 0.15
- **Melody register:** around MIDI note 72 (span 14 semitones)
- **Default keys:** F# minor, A minor, C minor, D minor, E minor, G minor, Bb minor, C# minor, F minor

Drums: none. Ambient loops are chords, melody and bass only.

Progressions it draws from (Roman numerals; lower case is minor, `°` diminished, `maj7`, `7`, `9` extensions):

- *minor*: i7 – iv7 – VII7 – IIImaj7 · iv7 – VII7 – IIImaj7 – VImaj7 · VImaj7 – V7 – i7 – i7 · i9 – VImaj7 – iv9 – V7#9 · i9 – iv9 · VImaj7 – VII7 – i9 – i9 · i – VI · i – iv
- *major*: Imaj7 – vi7 – ii7 – V7 · IVmaj7 – iii7 – ii7 – Imaj7 · ii7 – V7 – Imaj7 – vi7 · Imaj9 – IVmaj7 · I – IV · Imaj7 – IVmaj7
- *dorian*: i – IV · i7 – IV7 · i – IV – i – VII · i – VII – IV – i · i9 – IV9 · i7 – ii7 – IIImaj7 – IV7
- *lydian*: I – II · Imaj7 – II7 · I – II – vii – I · Imaj7 – vii7 – II – Imaj7

## Blends

Any styles can be mixed. In the chat: "70% trap 30% edm" (the percentage before each style), "trap x pop" or "R&B with drill drums" (50/50), or a blend saved by name in IT > Styles. Internally a blend is written `trap:0.70+edm:0.30`. The engine mixes the presets: drum grids step by step (each step's probability is the weighted mean), harmony pools by share, and the numbers (tempo, swing, richness and the rest) by weighted mean. The Composer network is conditioned on the same mix of its style embeddings, and a quarter of its training corpus is written from random two-style blends so it knows the space between styles.

Overridable numbers in a saved blend: `richness`, `swing`, `hat_rolls`, `ghost`, `density`, `syncopation`, `repeat_notes`, `chords_per_bar`.

See [[Genre Ontology]] for the 63 named genres and subgenres, most of which are blends of these presets.
