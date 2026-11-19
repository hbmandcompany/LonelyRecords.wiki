# IT portal

`it.lonelyrecords.com`: website operations, integrations, datasets, and everything that trains or tunes Typewriter.

| Page | What it is for |
| --- | --- |
| **Overview** | Health of the site, the Mac mini (online or not, queue depths) and recent jobs |
| **Typewriter** | The chat engine's settings: candidates, finalists, listeners, house weights, genre weight, network preference, the language model; **Train** the Composer; refit weights from feedback |
| **Styles** | The 23 presets, saved blends (name a blend and the chat understands the name), artist profiles fitted from recordings |
| **Compose** | The songwriter: write a whole song from a schema, with variations ranked by the genre Monte Carlo; **Analyze** a licensed file into a schema |
| **Research** | Research jobs: the Kitesurf agent reads public sources about a genre or artist and proposes changes, with quotes |
| **Genres** | The genre ontology: approve or reject proposed genres, edit conventions |
| **Intelligence** | Model slots and versions, baselines, the rights registry, catalog lookup, and **Label catalog** (scan, review and retrain on the label's sessions) |
| **Neural networks** | Build networks from layers (input, conv1d, LSTM, GRU, Transformer, attention, dense, dropout, norm, output) and train them on a dataset |
| **Datasets** | The `datasets` R2 bucket: training data and model checkpoints |
| **Library** | The IT Library: a wiki of artists, releases and genres (rap, trap, drill, gangsta rap lineage), with each artist's researched **Sound** profile for type beats |
| **Discography** | Release metadata pulled from MusicBrainz |
| **Integrations** | Every external service, what it needs and whether it is connected; Dropbox; **Google Workspace APIs** (Drive into the Locker, Google Meet rooms, Google Chat links) |
| **Logs** | Job logs and training logs |
| **Keys and deploys** | Worker secrets (rotate without a terminal) and deploys |

## Common tasks

**Train the Composer**: Typewriter > Train. It evaluates the new network against the live one on 80 briefs and promotes it only if it is at least as good. See [[Training Guide]].

**Teach the system the label's sound**: Intelligence > Label catalog > Scan, review each song (confirm the genre; exclude songs with uncleared samples or features), then Retrain everything.

**Make a sound the chat can ask for by name**: Styles > save a blend (for example "dark plugg" = 70% trap 30% R&B with more hat rolls). Then "a dark plugg loop" works in the chat.

**Research an artist for type beats**: Library > the artist > Research with Kitesurf. The profile appears on the artist's page with the quotes it came from.

**Copy drum kits from Drive**: Integrations > Google Workspace APIs > Google Drive into the Locker > open the folder > Copy folder. See [[Drum Programming and Samples]].

**Rotate a key**: Keys and deploys > the key > paste the new value. It is stored as a Worker secret through the Cloudflare API (needs `CLOUDFLARE_API_TOKEN`).
