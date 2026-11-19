# Deployment and operations

Everything runs on **Cloudflare**: one Worker, D1, R2, Workers KV, Email Service and Browser Run. Nothing runs on Vercel or Supabase.

## Bindings

| Binding | Resource | Used for |
| --- | --- | --- |
| `DB` | D1 `lonelyrecords-db` | Accounts, sessions, jobs, chat, calendar, Meet, intelligence, integrations |
| `LOCKER` | R2 `lonelyrecords-locker` | Shared files; Typewriter outputs; Drive imports |
| `DATASETS` | R2 `lonelyrecords-datasets` | Training data and model checkpoints |
| `EMAIL` | Email Service | Invites and password resets |
| `BROWSER` | Browser Run | Research browsing (Kitesurf) |
| `ASSETS` | Static assets | `public/` and the build output |

All declared in `cloudflare.config.ts`. Server code reads bindings with `import { env } from "cloudflare:workers"`; secrets are also on `process.env`.

## Deploying

- **From a terminal:** `npm run deploy` (builds with vinext and deploys).
- **From Git:** Workers & Pages > `lonelyrecords` > Settings > Builds, connect the repository, build `npm run build`, deploy `npm run deploy`. Every push to `main` deploys. Put the build trigger id in `CLOUDFLARE_BUILD_TRIGGER_ID` to enable the Deploy button in IT.

**Before a deploy that includes new migrations, run them first:**

```bash
npm run db:migrate
```

New code that reads a column or table before its migration runs will fail on those requests.

## Migrations

Add `migrations/00NN_name.sql`, try it with `npm run db:migrate:local`, then `npm run db:migrate`. D1 is SQLite: JSON as text, timestamps as ISO strings, ids as text UUIDs.

| Migration | Adds |
| --- | --- |
| 0001–0005 | Accounts, sessions, the portals, the Typewriter chat |
| 0006–0007 | Team chat, calendar, University, discography |
| 0008 | The catalog (IT Library) |
| 0009 | Meet |
| 0010–0013 | Music intelligence, contemporary music, the label catalog, artist styles |
| 0014 | The Office renamed to the Studio (portal ids, the sessions table, job copy) |
| 0015 | Google Chat space per channel; Studio Meet's waiting room (knocks, let in, invites) |

## Secrets

```bash
cf workers secrets put MAC_MINI_AGENT_TOKEN       # 64 hex characters; the same value in Typewriter's .env
cf workers secrets put APP_ENCRYPTION_KEY         # a long random string; set once, never change
cf workers secrets put GOOGLE_CLIENT_ID           # and the others as you get them
```

Once `CLOUDFLARE_API_TOKEN` is set (Workers Scripts: Edit, plus Workers Builds Configuration: Edit for the Deploy button), IT > Keys and deploys writes every other secret. The full list of names is in `.dev.vars.example` and `data/managed-keys.ts`. A secret declared in `cloudflare.config.ts` must exist before a deploy, or the deploy fails: set it first, or leave its declaration out until it does.

## First admin

```bash
npm run user:create -- you@example.com --superadmin
```

Prints a one-time link (valid 7 days) to choose a password. From then on invite people in Admin.

## DNS

The Worker is attached to the apex `lonelyrecords.com` as a custom domain and to `*.lonelyrecords.com/*` as a route. The wildcard route needs a proxied wildcard record: `AAAA`, name `*`, content `100::`, proxied. Records pointing at old hosting must be removed first.

## Email

`cf email sending enable lonelyrecords.com` adds the sending records. Until then Admin shows invite and reset links to copy by hand.

## The Mac mini

| Task | How |
| --- | --- |
| Install or update | Pull the Typewriter repository into the service checkout, `pip install -e '.[intel]'`, `./install.sh` (reloads the `launchd` agents) |
| Health | `typewriter status`; IT > Overview shows "Mac mini online" from the chat worker's polls |
| Logs | `~/.typewriter/logs/*.log`; IT > Logs for jobs |
| Models | `~/.typewriter/models/`, mirrored to the `datasets` bucket under `_models/` |
| Language model | Ollama on the Mac mini with `gpt-oss:20b`; `TYPEWRITER_LLM_KEEP_WARM=1` on a machine dedicated to Typewriter |

## Limits worth knowing

- **Request bodies** are capped by the plan (100 MB on most). The Locker uploads files over 80 MB in 64 MB resumable parts, so there is no practical file size limit. Dropbox uploads through the site go in one request (150 MB).
- **Subrequests per request** are limited on Workers, which is why Drive imports copy in batches of 8 files per request and plan folders up to 2,000 files.
- **Passwords** use PBKDF2 with 100,000 iterations, the Workers maximum.
- **Caches** (YouTube, Dropbox) use the Workers cache API, which is per data centre.

## Before going live with a release

1. `npm run typecheck` and `npm run lint` clean.
2. Typewriter: `ruff check typewriter tests` and `pytest` green.
3. `npm run db:migrate`, then deploy.
4. New OAuth redirect URIs registered (for example `studio.` addresses in the Dropbox and Google consoles).
5. Mac mini updated and its services restarted.
6. A smoke test: sign in to each portal, ask the chat for a loop and a full beat, open IT > Integrations.
