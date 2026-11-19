# Training guide

How to train Typewriter's networks, what data they need, and how to tell whether a new model is better.

## Train from IT, not from a terminal

Queue training from the **IT portal**:

| What | Where |
| --- | --- |
| The Composer | IT > Typewriter > **Train** |
| IT's own networks (melody, drums, tagging, stems, mastering) | IT > Neural networks > a network > Train |
| The music-intelligence models | IT > Intelligence |
| Everything, on the label's sessions | IT > Intelligence > Label catalog > **Retrain everything** |

The job goes into the `training` queue and the Mac mini's **training worker** (a `launchd` service) takes it. Progress, metrics and the log stream back into the job, and Cancel stops it at the next epoch. The worker is independent of any terminal or remote session, so closing a laptop or ending a session never stops a run.

Runs started by hand from a terminal stop when that terminal or session ends. That is the usual reason a run "crashes" halfway; queue it from IT instead.

## Do we need cloud GPUs?

Not for these models. The Composer is about 5 million parameters and the intelligence models are 0.1 to 1 million. On the Mac mini's GPU (Apple MPS):

| Run | Time |
| --- | --- |
| Composer fine-tune (book progressions + genre corpus) | about 10–13 minutes, about 43,000 tokens a second |
| Composer from scratch on 100,000 synthetic loops | a little over an hour |
| Each family model (A–E) | 4–12 seconds |
| Shared embedding | about 12 seconds |

A rented GPU would save minutes and would mean moving datasets off the Mac mini; some of them, such as personal-use books, must stay on it. Cloud GPUs become worth it for models a hundred times larger (generating audio directly, hundreds of millions of parameters) or for long hyperparameter searches.

## Data

| Kind | Format | Goes to |
| --- | --- | --- |
| MIDI | `.mid`, `.midi` | IT > Datasets (the `datasets` R2 bucket), a top-level folder per dataset |
| Scores | MusicXML (`.musicxml`, `.xml`, `.mxl`), MuseScore (`.mscx`, `.mscz`) | Same |
| Harmony analyses | RomanText (`.rntxt`), `progressions.txt` | Same |
| Audio you own | MP3, WAV, FLAC, AIFF, OGG | Same (for tagging, profiles, production features) |
| The label's sessions | Stems, bounces, MIDI in Dropbox | Imported by the label-catalog job |

The training worker downloads a dataset through the Worker to the Mac mini (incrementally: unchanged files are skipped).

- **Every source needs a licence** recorded in the rights registry (IT > Intelligence): creator, acquisition, restrictions, expiry, permission. A pending or revoked permission, or a passed expiry, takes the source out of the next dataset version.
- `typewriter dataset <folder>` reports what a folder holds (files read, loops cut, how they measure) before anything trains.
- A piece is left out when more than a tenth of its notes fall between sixteenths, or its meter is not on the grid, so nothing is learned garbled.

## What makes training better

1. **The label's own sessions.** Nothing else teaches the network the label's sound. Get stems and MIDI into Dropbox `Sessions/<song>/Stems` and `/MIDI`, then Scan and review in IT > Intelligence > Label catalog.
2. **MIDI of contemporary music the label has rights to.** MIDI is the cleanest training material: no transcription errors.
3. **Clean, labelled genres.** Confirm genres in the Label catalog review; only confirmed genres become training labels.
4. **Feedback.** Thumbs in the chat refit the likeability weights (from eight votes) and will train a preference model.

One-shot drum samples do not train the pattern models; they are for rendering. See [[Drum Programming and Samples]].

## Reading the results

- **Composer**: a run ends with its score and the live checkpoint's score on the same 80 briefs, the share of valid loops, and the promotion decision (`metrics.promotion`). Promoted only if at least as good; the old one is archived.
- **Intelligence models**: approved only if they beat every baseline on every headline metric on held-out music; replace a live model on the same data only if strictly better.
- **Losses**: training and validation loss per epoch. Validation going up while training goes down is overfitting; early stopping handles it, counting patience only from the second half of training.

## Commands on the Mac mini

```bash
typewriter status
typewriter composer train --model composer-candidate --dataset <name> --resume --no-upload
typewriter composer evaluate --model composer-candidate --briefs 80
typewriter train <network-id>
typewriter intel --help
typewriter intel label --retrain
typewriter intel rollback <slot>
tail -f ~/.typewriter/logs/*.log
```

Prefer the IT buttons. Use these for debugging, and when you start a long run by hand keep it attached to a process that outlives your session.
