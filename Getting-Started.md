# Getting started

## For producers and the team

1. **Get an invite.** An admin adds you in the Admin portal and chooses which portals you can open. If the label's Google Workspace domain is allowed, signing in with your Workspace Google account is enough.
2. **Sign in** at `studio.lonelyrecords.com` with Google or your email and password. One sign-in covers every portal you have access to.
3. **Open the chat** (bottom right on every Studio page) and ask for something:
   - `a dark trap loop in C# minor, 142`
   - `a Lil Durk type beat`
   - `a house groove at 124, deep chords`
   - `what can you make for me?`
4. **Read** [[Typewriter Chat]] for everything the chat understands, and the genre guide for your lane: [[Rap and Hip-Hop Production]], [[Pop Production]], [[EDM and Dance Production]], [[RnB Soul Afro and Latin Production]].

## For engineers: the website

Requirements: Node.js (current LTS), npm, and a Cloudflare account with access to the label's Worker for deploys.

```bash
npm install
npm run db:migrate:local       # create the local D1 database (once, and after new migrations)
npm run dev                    # http://localhost:3011
npm run user:create -- you@example.com --superadmin --local   # prints a link to choose a password
```

Locally the portals are at `http://studio.localhost:3011`, `it.localhost:3011`, `bank.localhost:3011`, `admin.localhost:3011` and `agency.localhost:3011` (browsers resolve `*.localhost` by themselves). Plain `localhost:3011` is the public website (the night-sky homepage, artists, about), like `lonelyrecords.com`.

Local secrets go in `.dev.vars` (copy `.dev.vars.example`). Nothing is required to start; each integration says on IT > Integrations what it still needs.

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server in the local Workers runtime (workerd) |
| `npm run build` | Production build |
| `npm run start` | Serve the production build locally |
| `npm run deploy` | Build and deploy to Cloudflare |
| `npm run typecheck` | Generate Worker and route types, run `tsc` |
| `npm run lint` | ESLint |
| `npm run db:migrate:local` | Apply D1 migrations locally |
| `npm run db:migrate` | Apply D1 migrations to the live database |
| `npm run user:create` | Create or promote an account and print a one-time password link |

**This is not the Next.js you may know.** The site runs Next.js 16 through vinext on Workers; APIs and conventions differ from older versions. Read the guides in `node_modules/next/dist/docs/` before changing framework-level code.

## For engineers: Typewriter (the Mac mini)

Requirements: macOS 14+ on Apple silicon, Python 3.11 or 3.12, and the Worker deployed with `MAC_MINI_AGENT_TOKEN` set. Optional: Ollama with `gpt-oss:20b` for lyrics and conversation, and `nomic-embed-text` for the library.

```bash
git clone <typewriter repository> ~/lonelyrecords-typewriter
cd ~/lonelyrecords-typewriter
./install.sh               # venv, PyTorch with MPS, ~/.typewriter/.env, launchd agents
```

Set in `~/.typewriter/.env`:

```
TYPEWRITER_SITE_URL=https://it.lonelyrecords.com
TYPEWRITER_AGENT_TOKEN=<same value as the MAC_MINI_AGENT_TOKEN Worker secret>
```

Then `./install.sh` again to reload. `typewriter status` shows the agent, workers and queues. For the music-intelligence extras: `pip install -e '.[intel]'`.

Development:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
ruff check typewriter tests
pytest
```

The tests need no network, no GPU and no Ollama.

**Do not stop workers with `pkill -f` on a path**: the development checkout and the installed service share path fragments, and a pattern can match the live `launchd` workers. Test a worker with its `run_once()` and scratch `TYPEWRITER_*` settings instead.

## Where to go next

- [[Architecture]]: how the Worker, D1, R2 and the Mac mini fit together.
- [[Deployment and Operations]]: deploys, migrations, secrets, DNS.
- [[Integrations]] and [[Google Workspace]]: connecting Dropbox, Google, Stripe, Plaid, YouTube.
