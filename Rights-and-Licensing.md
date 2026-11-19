# Rights and licensing

A label lives on rights. These are the rules the system follows, and the rules for anyone adding material to it.

## What Typewriter makes

- **Original notes.** Every loop, beat and song is written by the engine and the Composer. An artist's name ("a Lil Durk type beat") sets a style mix and controls; no melody, sample, lyric or recording of theirs is used.
- **No voices.** Nothing sings or raps, and **no voice is ever imitated or cloned**. Verses leave room for a real artist.
- **Synthesized sound.** The renderer and the drum kits are Typewriter's own synthesis, with no samples, so the audio carries no third-party rights.
- **Lyrics** from the local language model are new text. Check them as you would any co-writer's before release.

Commercial competitiveness is never claimed from internal scores; the likeability numbers are a model of taste, not a measurement of audiences.

## What the models learn from

Only **authorized material**:

| Source | Licence | Notes |
| --- | --- | --- |
| The label's own sessions | Owned | Each song is reviewed in IT before training; a song listed for the first time is held out of that run so it can be excluded |
| Typewriter's own loops | Owned | Reported apart from independent data |
| Groove MIDI Dataset | CC BY 4.0 | Drum performances |
| FMA, commercially licensed tracks only | CC BY / CC0 / public domain | Non-commercial, no-derivatives and share-alike tracks excluded |
| Bach chorales and RomanText analyses | Public domain music; corpus encodings from music21 | |
| OpenScore Lieder | CC0 | 300 songs |
| Harmony and analysis books | The label's own copies; one is a demo edition marked for personal use | Kept on the Mac mini only: the books, the data read from them and their library index are never uploaded or published. Only chord labels of public-domain works are extracted. A full licence for the demo edition would make its use cleaner |

Every file has its creator, licence, URL and restrictions recorded (`PROVENANCE.jsonl`), and the **rights registry** in IT > Intelligence records acquisition, restrictions, expiry and permission per source. A pending or revoked permission, or a passed expiry, removes the source from the next dataset.

## What is never used for training

- **Streaming services' content.** Spotify's terms forbid using its content to train or feed a model. Spotify is used only for search and links, every Spotify record is marked prohibited, and the schema validator refuses it. Its audio features are never called; nothing is downloaded or streamed.
- **Ripped audio.** The research agent's domain policy blocks rippers and media CDNs.
- **Anything without a source.** If you cannot say where it came from and under what licence, it does not go in.

## Research

The research agent reads **public** pages only, respects robots.txt, waits at least 4 seconds between hits on a domain, and keeps a sentence only when it can quote it word for word from the page. Research material is kept apart from training material: it shapes styles and settings, with the quotes attached, and is never trained on as music.

## Samples and drum kits

- **Uncleared samples** in a session make the song unusable for training and risky to release. Exclude such songs in the Label catalog review.
- **Drum kits from the internet** (forums, Reddit, "free kit" downloads) often contain sounds taken from commercial packs or records. Use kits with a clear royalty-free licence or that the label made, keep the licence next to the kit (`LICENSE.txt` in the Drive folder), and leave out anything without one.
- The label-catalog import skips folders named samples, sample pack, Splice, loops, references and remixes for this reason.

## Featured artists

A song with a featured artist the label does not own the rights to should be excluded from training in the Label catalog review, even when the session is in the label's Dropbox.

## Personal data

Sign-in data, emails and tokens stay in D1, sealed where they are secrets. Integrations are read-only wherever possible (Stripe, Gmail, Calendar, Drive). Nothing about people is sent to research or training.
