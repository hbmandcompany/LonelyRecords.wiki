# Architecture

## One Worker, many hosts

Everything on the web side is **one Cloudflare Worker** built with vinext (Next.js App Router on Workers). It answers `lonelyrecords.com` and every subdomain through a wildcard route, and `proxy.ts` decides what each request is by its hostname:

| Host | What it serves |
| --- | --- |
| `lonelyrecords.com` | The public site, pure black: the night-sky homepage, artists, about, contact (with paid demo submission), YouTube |
| `press.` `careers.` | Press stories, job postings |
| `store.` | The old shop address: redirects to the homepage |
| `studio.` `it.` `bank.` `admin.` `agency.` | The signed-in portals |
| `office.` | The Studio's old address. Pages redirect to `studio.` with a 308, and the Mac mini's agent API still answers there |

A portal's subdomain is its id, and its pages live under `app/<portal>/`. `proxy.ts` looks the session up in D1, sends signed-out visitors to `/login`, sends people without access to `/no-access`, and rewrites the path into the portal's route folder.

## Cloudflare services

| Binding | Service | Holds |
| --- | --- | --- |
| `DB` | **D1** (SQLite) | Accounts, sessions, team chat, calendar, Meet signalling, chat jobs, training jobs, the IT Library, genres, intelligence registry, integrations (tokens sealed with AES-GCM) |
| `LOCKER` | **R2** | The Locker: the team's shared drive, Typewriter's beats and loops, Drive imports |
| `DATASETS` | **R2** | Training datasets and model checkpoints (`_models/...`) |
| KV | **Workers KV** | Small caches |
| `BROWSER` | **Browser Run** | Research browsing through Kitesurf, with Chromium and a plain fetch as fallbacks |

The schema is in `migrations/` (applied with `npm run db:migrate`). Secrets are Worker secrets, rotated from IT > Keys and deploys.

## The Mac mini: Typewriter

The heavy work runs on the label's Mac mini (Apple silicon), in a Python service called **Typewriter**. It runs as five `launchd` processes:

| Process | Job |
| --- | --- |
| `agent` | A small HTTP service the portals call: health, open apps, wake workers, list models |
| `worker chat` | Answers the Studio chat: loops, full beats, lyrics, synth patches, drum kits, conversation |
| `worker training` | Trains the Composer, IT's own networks and the music-intelligence models |
| `worker generate` | Generates MIDI from IT's trained networks into the Locker |
| `worker assets` | Runs the installed image, video and audio tools for the Agency portal |

Plus research and music workers for the contemporary music intelligence (web research through Kitesurf, song writing and analysis).

### How a chat message becomes music

```
Studio chat ──▶ /api/typewriter/send ──▶ lib/typewriter/brief.ts reads the message into actions
                                          (compose, beat, lyrics, patch, kit, talk) ──▶ D1 job, queue "chat"
Mac mini chat worker ──▶ POST /api/agent/claim/chat?wait=20 (long poll) ──▶ claims the job
                    ──▶ runs each action, reporting stage, words and finished blocks as it goes
                    ──▶ uploads beats and files to R2 through the Worker
Browser ──▶ polls the job, shows the work as it happens, plays the result
```

The website reads requests **without a language model**: a deterministic reader turns "8 bars of dark R&B at 80 in F# minor" into a precise brief. The Mac mini therefore never has to guess what was asked. The local language model (Ollama, `gpt-oss:20b`) writes lyrics and conversation, and when a chat message is really a request it answers with a `MAKE:` line that the worker runs.

### The agent contract

The Mac mini only calls out: it claims jobs and reports through the Worker's token-protected `/api/agent/*` endpoints, and downloads and uploads datasets and files through them. It holds no database or cloud credentials, only the shared `MAC_MINI_AGENT_TOKEN`. The full contract is `docs/mac-mini-agent.md` in the repository.

## Sign-in and access

- People sign in with **Google** or with an **email and password**. Nobody signs up on their own: an admin invites them, or they are on the allowed Google Workspace domain.
- One session cookie covers every subdomain, so one sign-in opens every portal the person may use.
- Access is the `portals` list on each account. A `superadmin` can open all of them.

## Where things are in the code

```
app/(site)/                     public website
app/{it,admin,studio,bank,agency}/   portals: login, no-access and (app) dashboards
app/auth/                       Google sign-in callback, password links
app/api/                        storage (R2), integrations, team chat, Meet, Typewriter, Google, agent API
components/                     site and portal UI (components/portal/*)
data/                           editable public content (releases, artists, press, store, careers)
lib/                            auth, sessions, D1, R2 storage, integrations, Google, Meet, team chat
lib/typewriter/                 the chat: request reader, job store, browser synth, MIDI and Scripter writers
lib/music/                      artist styles (type beats), music stores
migrations/                     D1 schema
proxy.ts                        hostname routing, session check, portal access
cloudflare.config.ts            the Worker: bindings, routes, domains, secrets
docs/                           runbooks
```

Typewriter's layout (separate repository):

```
typewriter/agent.py, cli.py, hub.py, language.py, library.py
typewriter/workers/   chat, training, generate, assets, research, music
typewriter/music/     theory, styles, the theory engine, likeability, compose search, beat arrangement, tokens
typewriter/ml/        the Composer network and IT's own networks
typewriter/intel/     music intelligence: schema, extractors, datasets, models, genres, songwriter, renderer
```
