# Music intelligence

Beyond the Composer, Typewriter has a set of smaller models that learn **the musical decisions that make songs work** (rhythm, harmony, melody, arrangement, vocal structure, production) from authorized music, rather than a network that memorizes recordings. Every model is judged on held-out music against simple baselines before it can go live.

Code: `typewriter/intel/` on the Mac mini. Site side: `lib/intelligence/`, `app/api/it/intelligence/*`, `app/api/agent/intelligence/*`. Screens: IT > Intelligence, IT > Genres, IT > Research, IT > Compose, IT > Library.

## The feature schema

Every piece (MIDI, MusicXML, MuseScore, or authorized audio) is decomposed into one **versioned feature record** with families:

| Family | Covers |
| --- | --- |
| A Rhythm | Meter, tempo, onsets, syncopation, drum patterns (four on the floor, backbeat, half-time, dembow, hat subdivision and rolls, fills, humanization) |
| B Harmony | Key and mode, chroma, chord vocabulary, progressions |
| C Melody | Intervals, contour, range, rhythm of the top line |
| D Arrangement | Sections, layering, energy over time |
| E Vocal structure | Where the vocal sits, phrase lengths (no voice is ever synthesized) |
| F Production | Spectrum, dynamics, width, sidechain depth, sub sustain (from audio) |

Plus **drums and bass** for contemporary music: kick syncopation, hat triplets and 32nds, 808 glides, octave jumps, kick alignment, off-beat bass.

Every value records **how it is known**: measured, observed (stated by a source, with the quote) or hypothesized, and the evidence level: **A** text and metadata, **B** MIDI and scores, **C** authorized audio. A reference song's BPM, key, progression and sections can never be hypothesized: they must be measured or quoted.

## The models

| Model | Learns | Status |
| --- | --- | --- |
| A Rhythm | Masked feature prediction on rhythm | Live (shadow use) |
| B Harmony (+ mode) | Harmony; mode classification 81.1% vs 56.2% for logistic regression | Live (shadow use) |
| C Melody features | Melody | Live (shadow use) |
| C Melody sequence | Next interval, causal Transformer | Approved, kept out of production (margin is noise) |
| D Arrangement | Arrangement | Live (shadow use) |
| E Vocal structure | Vocal structure | Live (shadow use) |
| F Production | Production features from FMA audio (CC BY / CC0) | Live |
| Shared embedding | One 64-d embedding across families, contrastive; same-piece retrieval 87.8% vs 81.0% for raw features | Live in shadow mode |
| Drum groove model | Next sixteenth step on Groove MIDI (CC BY 4.0): 61.2% vs 30.0% (4-gram) and 57.2% (repeat last bar) | Live; not yet generating drums |
| Genre classifier, MIDI | 12 genres | Logistic regression live (45.7%, top-3 81.3%); the network tied, not approved |
| Genre classifier, audio | 8 genres | Logistic regression live (36.6%, top-3 68.3%); the network lost, not approved |

**Shadow mode** means the model runs and its opinion is recorded beside each loop, but it does not yet change what the chat picks. These are small models on a small corpus: they learned real structure beyond the baselines, not finished taste.

## Genres, research and the songwriter

- **Genre ontology**: 63 genres with presets and conventions, growing through review. See [[Genre Ontology]].
- **Research agent** (IT > Research): reads public pages about a genre or artist through Cloudflare Browser Run with **Kitesurf**, respecting robots.txt (cached a day), a domain policy and at least 4 seconds between hits on one domain. Every finding carries a verbatim quote, and **a finding whose quote is not on the page is dropped**. It then writes loops in the genre, measures them against what the sources describe (half-time snare, four on the floor, hat rolls, triplets, 808 glides, dembow, swing, off-beat bass, stated tempos) and proposes parameter changes for IT to review.
- **Catalog lookup**: MusicBrainz (CC0, usable as metadata) and optionally Spotify for search and links only. Spotify's terms forbid using its content to train or feed a model, so every Spotify row is marked prohibited and the schema validator refuses it. Audio features are never called.
- **Songwriter** (IT > Compose): writes a whole original song from a schema: genre weights, BPM, key, mood, energy and the genre's section layout. The hook is written first; verses are rewritten on repeat; transitions get fills, snare builds, hat rolls and pre-drop drop-outs; 808s glide in trap, drill, hip-hop and hyperpop. About 3½ minutes (club genres about 4). Several variations come back, ranked by the song-level genre Monte Carlo. Output: full MIDI, one MIDI per part, and an arrangement map with every decision and where it came from.
- **Renderer**: an original synthesizer with no samples (drums, 808 with glides and saturation, pads, keys, FM bells, plucks, leads, sidechain for club genres, convolution reverb, soft-clipped master). Checked by measuring its own output: a trap render written at 142 BPM in B♭ minor measured 142.07 BPM in B♭ minor.
- **IT Library**: a wiki-style library of artists, releases and genres (trap, drill and gangsta rap lineage), the source for type beats. See [[Full Beats and Type Beats]].

## The label's catalog

The label's own sessions are what the models most need. **IT > Intelligence > Label catalog** runs it as one job:

1. **Sync** genres, rights and IT's per-song decisions.
2. **Import** every audio and MIDI file under the chosen Dropbox folders (default `Sessions`), read-only through the site. Folders named samples, sample pack, Splice, loops, references, remixes, Typewriter or trash are always skipped.
3. **Transcribe and check**: each stem's role from its name (808, bass, lead, vocal, kick, snare, hats); 808, bass and lead lines with pYIN (glides kept); drums from band-wise onsets. A **self-check** re-synthesizes the notes and compares them with the stem; only songs scoring **0.70 or more** become training MIDI.
4. **Report** every song to IT. **A song listed for the first time is held out of that run**, so IT can exclude songs with uncleared samples or featured artists the label does not own before anything learns from them.
5. **Retrain** every model through its held-out gate.
6. **Fine-tune a copy of the Composer** that replaces the live one only if it does at least as well on the same 80 briefs.
7. **Publish** the registry to IT.

**Scan** stops after step 4; **Retrain everything** runs it all.

## Registry and promotion

Statuses: draft → training → evaluating → **approved** or **failed** → **active** → **archived**. A model is approved only if it beats **every** baseline on **every** headline metric on the held-out test split. On the same data, a new model goes live only if it is **strictly better** than the live one; a rerun that is worse or equal never replaces it. Replaced models are archived, and `typewriter intel rollback <slot>` puts one back.

## What is not done yet

- No label-owned sessions have been trained on yet: the pipeline is built and waits for them.
- Stem transcription is monophonic; chords and pads are not transcribed.
- Loops do not glide (only full beats and songs have 808 slides).
- The drum groove model is trained but does not yet write the chat's drums.
- No vocals, by design: no voice cloning.
- No preference model trained on feedback yet (thumbs are recorded).
- Internal scores are not a claim of commercial competitiveness.
