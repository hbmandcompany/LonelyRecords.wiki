# Likeability and the Monte Carlo listeners

Every loop Typewriter writes is judged before you hear it. Two simulations do the judging: the **likeability Monte Carlo** (would people keep listening?) and the **genre-aware Monte Carlo** (is it a good example of its genre?). They pick the winner among the candidates.

These are **models of taste, not measurements of real audiences**. They make the engine choose better loops; they do not predict streams or chart positions.

## Likeability

### Features

Each loop is measured on **31 features in six groups** (`typewriter/music/likeability.py`; the house weight of each is in brackets):

| Group | Features |
| --- | --- |
| Melody | Stepwise motion (0.05), leaps that resolve (0.04), melodic range (0.03), one clear peak (0.04), in the key (0.07), chord tones on strong beats (0.07), natural 1/f contour (0.03), motif repetition (0.08), cadence (0.05) |
| Harmony | Chord progression (0.07), voice leading (0.04), tension and release (0.03), sonority (0.06), chords close in chord space (0.04), few notes in use at a time (0.03), one clear centre (0.03) |
| Counterpoint | No parallel fifths or octaves (0.03), independent voices (0.03), dissonance handled (0.04), voice leading by the book (0.04), non-chord tones handled (0.03) |
| Rhythm | Syncopation (0.05), clear pulse (0.04), metrical tension (0.03), note density (0.04) |
| Groove | Backbeat (0.03), bass locked to kick (0.03), hat flow (0.02) |
| Form | Phrase structure (0.04), loop seam (0.04), register balance (0.02) |

The heaviest single feature is **motif repetition**: a hook that comes back is what the model rewards most. The genre profiles reweight these for each genre.

Most features follow an **inverted U**: some syncopation is liked, none is dull, too much is confusing. Each is scored against a preferred amount.

Three come from Dmitri Tymoczko's *A Geometry of Music* (chord proximity, macroharmony, centricity). The sweet spot for chord proximity was measured on real music: successive chords lie about 0.8 of a semitone per voice apart. Two come from the textbook reading of the loop (Roman numerals, cadences, voice-leading rules).

### The listeners

**2,000 simulated listeners** each get their own weights (drawn around the house weights), their own tolerance and their own preferred complexity. Each hears the loop **on repeat**:

- Their **engagement** is a mean-reverting random process driven by Brownian noise.
- **Familiarity** lifts it over the first few plays; **habituation** wears it down, sooner for a simple loop than for one with something left to notice.
- A listener **skips** when engagement falls below their threshold.

The score combines **appeal and staying power**, with a confidence interval, the **share who liked it** and **how many plays it lasts**. The loop card shows the score, the range and the reasons.

### Learned harmonic expectation

The listeners know what chord usually comes next. Their expectation is learned from **23,028 chord-to-chord moves** in phrase-by-phrase analyses of real repertoire: each chord move counts, for 40% of its harmony score, by how often it follows the chord before. Genres that care little about harmony (trap, drill) weigh it lightly, so their one- and two-chord loops are not punished.

### Learning the house taste

Thumbs up and down in the chat are recorded. From IT > Typewriter, the house weights are **refit** from them by logistic regression once there are at least eight votes.

## The genre-aware Monte Carlo

`typewriter/music/genre_eval.py`. **Profiles** for trap, drill, hip-hop, pop, dance-pop, R&B, house, techno, EDM, afrobeats, amapiano, reggaeton, hyperpop and ambient; hybrids blend them.

**Thirteen dimensions**, each scored 0 to 1 with a reason:

| Dimension | Asks |
| --- | --- |
| Genre consistency | Does it have the genre's signature? (plus the live genre classifier's opinion) |
| Rhythmic coherence | Do the parts agree on the grid? |
| Groove | Does it move the way the genre moves? |
| Harmonic compatibility | Does the harmony suit the genre? (one-chord loops not punished where they belong) |
| Melodic originality | Is the melody more than a scale run? |
| Hook strength | Is there a memorable, repeated idea? |
| Arrangement development | Does it go somewhere? |
| Energy progression | Does the energy build where it should? |
| Section transitions | Are changes prepared (fills, drop-outs)? |
| Bass and drum interaction | 808 with the kick in trap; off-beat bass in house |
| Production compatibility | Do the instrument roles fit the genre? |
| Repetition and variation | Enough repetition to be catchy, enough change to stay interesting |
| Overall coherence | The classical likeability model, with its classical groups scaled down per genre |

Listeners draw their own weights around the profile and like a piece when its appeal clears their own threshold.

**In the chat**, candidates are pre-ranked with genre-adjusted weights, and the finalists are chosen **half by likeability and half by the genre Monte Carlo** (`genreWeight` 0.5; 0.25 for ambient). The chat job's search stats carry the full genre report.

## Settings in IT

IT > Typewriter holds the engine settings: how many candidates each side draws, how many finalists are played to the listeners, how many listeners, the house weights, the genre weight, per-genre profile overrides (`genreProfiles`), and whether the network is preferred. Changes apply to the next request.

## Why a simulation, not a trained judge?

A judge network trained on charts or streams would need audio from streaming services, which their terms forbid for model use, and would learn popularity, not quality. The listener simulation is transparent (every score has reasons), tunable from IT, and learns the label's own taste from its thumbs. A preference model trained on the label's feedback is planned once there are enough votes.
