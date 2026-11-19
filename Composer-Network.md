# The Composer network

The Composer is Typewriter's music Transformer: a neural network that writes loops (chords, melody, counter-melody, bass and drums) token by token, conditioned on a style, key, tempo and feel. It runs on the Mac mini's GPU (PyTorch on Apple's MPS).

## Shape

| | |
| --- | --- |
| Type | Decoder-only Transformer (the GPT family of architectures) |
| Size | 6 blocks, width 256, 8 attention heads, 768 tokens of context |
| Parameters | 5,087,489 (about 5.1 million) |
| Vocabulary | 464 tokens |
| Heads | Next-token prediction, plus a second head that predicts the likeability of what has been written |
| Code | `typewriter/ml/composer.py`, `composer_train.py`, `composer_pipeline.py`; tokens in `typewriter/music/tokens.py` |

It is small on purpose: a loop is a few hundred tokens, and a 5-million-parameter model trains in minutes on the Mac mini and answers in seconds. Language models are thousands of times larger because language is; loops are not.

## How it reads and writes music

A loop is a sequence of tokens:

1. **A prefix** that states the brief: the style (or the style mix), mode, meter, length, tempo, target likeability and feel.
2. **The chords.**
3. **Each voice** in turn: melody, counter-melody, bass, drums.

**Pitches are written relative to the key**, so what it learns in C minor holds in all twelve minor keys.

**A grammar guarantees valid music.** At every step, tokens that would break the format are masked out before sampling. Even an untrained network can only produce a loop that parses; training is about making it a good one.

**Style mixes.** Each style has a learned embedding; a blend ("70% trap 30% EDM") conditions the network on the weighted mix of the embeddings. A quarter of the training corpus is written from random two-style blends so the network knows the space between styles.

## How it is used in the chat

For every loop, Typewriter runs a **search**, not a single guess (`typewriter/music/compose.py`):

1. **Candidates**: the theory engine writes loops to the brief from rules and controlled randomness, and the Composer samples more. For type beats and full beats the network draws at least 32 candidates.
2. **Rank**: every candidate gets a quick likeability score from its measured features, with the weights adjusted for the genre.
3. **Listen**: the finalists are played to 2,000 simulated listeners (the likeability Monte Carlo) and judged by the genre-aware Monte Carlo, half and half.
4. **Pick**: the best wins. For type beats and full beats the network's best finalist wins as long as it is within **5 points** of the overall best, because it has learned contemporary patterns.

The chat shows a **Network** badge when the network wrote the winner.

## Training data

All authorized (see [[Rights and Licensing]]):

| Source | What it contributes |
| --- | --- |
| The theory engine's own loops | Tens of thousands of loops in all 23 styles, filtered by the likeability and genre scores, so the network learns each style's grammar |
| Progressions from harmony books | Roman-numeral progressions (from *Tonal Harmony*) and phrase-by-phrase analyses of real repertoire (from an analysis text), with loops written over them in every style and key |
| Real scores | Bach chorales (MusicXML with their RomanText analyses) and 300 songs from the OpenScore Lieder corpus (CC0), cut into four- and eight-bar loops |
| The label's own sessions | Stems and MIDI from the label's Dropbox, transcribed and self-checked (only transcriptions scoring 0.70 or more are used). Pipeline built; waiting for the sessions to be reachable |
| MIDI and scores in a dataset folder | Anything added under IT > Datasets, weighted above the synthetic loops |

## Versions and promotion

A new Composer never replaces the live one just because training finished:

- Every training run ends with an **evaluation on the same 80 briefs** against the live checkpoint.
- It is **promoted only if it does at least as well** (within a small tolerance). Otherwise it is kept as a candidate and the chat keeps the live one.
- The replaced checkpoint is archived (`models/composer-archive/<time>/`), so a rollback is a copy.
- Set `promote: "always"` in the network's hyperparameters in IT to override.

| Checkpoint | Trained on | Score on 80 briefs | Status |
| --- | --- | --- | --- |
| Contemporary fine-tune | 24,000 loops kept from 60,000 across all 23 presets, selected by the contemporary score | 74.72 vs 73.85, 100% valid | Replaced by the next one |
| Analysis-book fine-tune | Loops written over 3,405 progressions from analysed repertoire, plus the genre-selected corpus | 74.11 vs 74.17 (within tolerance); network 74.11 vs theory engine 73.35; 99.8% valid | **Live** |

## Commands (on the Mac mini)

```bash
typewriter composer write --style trap --key "C minor" --tempo 140 --bars 8 --out ~/Desktop/loop.mid
typewriter composer train                        # corpus, train, evaluate, publish
typewriter composer train --model composer-candidate --dataset real-music --resume --no-upload
typewriter composer evaluate --model composer-candidate --briefs 80
typewriter composer publish                      # upload the checkpoint to the datasets bucket
```

The usual way is IT > Typewriter > **Train**, which queues the job for the training worker. See [[Training Guide]].

## What it is not

- It does not generate audio. It writes notes; the renderer turns them into sound.
- It does not imitate artists. An artist's name sets a style mix and controls; the notes are the network's own.
- It is not trained on streaming services' audio or on anything without a licence.
