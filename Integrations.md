# Integrations

Every external service, what it powers, and how it connects. **IT > Integrations** shows the status of each; **IT > Keys and deploys** rotates keys.

## How connections are stored

- **API keys** (Stripe, YouTube, Cloudflare, the Mac mini) are Worker secrets.
- **OAuth connections** (Dropbox, Google, YouTube analytics) and **Plaid tokens** are stored in D1, read only by server code, and sealed with AES-GCM under `APP_ENCRYPTION_KEY`, so a copy of the database is not enough to use them. Set that key before connecting anything, and never change it.
- OAuth connections are made **once for the whole label**, by whoever connects the label's shared account.

| Service | Kind | Powers | Needs |
| --- | --- | --- | --- |
| Dropbox | OAuth | Studio Files and dashboard; the label-catalog import for training | `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`; optional `DROPBOX_ROOT_FOLDER` |
| Google Workspace | OAuth | Sign-in; Drive, Gmail, Calendar, Admin directory; Drive into the Locker; Google Chat mirror | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`. See [[Google Workspace]] |
| YouTube | OAuth + key | Channel analytics; the live player and replays on the public YouTube page | The Google client; `YOUTUBE_API_KEY`, `YOUTUBE_CHANNEL_ID` |
| Stripe | Key (read-only) | Bank revenue: sources, cash flow, products, countries, payouts; demo submission fees | `STRIPE_SECRET_KEY` (a restricted read key); `DEMO_PAYMENT_URL` for demos |
| Plaid | Plaid Link | Bank accounts, balances, transactions | `PLAID_CLIENT_ID`, `PLAID_SECRET`, `PLAID_ENV` |
| Cloudflare | Key | Deploys and key rotation from IT | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_BUILD_TRIGGER_ID` |
| Mac mini (Typewriter) | Key | The chat, training, generation, research, remote apps | `MAC_MINI_AGENT_URL`, `MAC_MINI_AGENT_TOKEN`, `MAC_MINI_REMOTE_URL` |
| Meet providers | Keys (optional) | Studio Meet media: built-in by default; Cloudflare Realtime, LiveKit, Daily or the Zoom Video SDK could carry it inside the Studio later. Link-only services (Google Meet) are not used | `MEET_PROVIDER` and that provider's keys |
| Cloudflare TURN | Keys | A relay for the built-in calls on strict networks | `CLOUDFLARE_TURN_KEY_ID`, `CLOUDFLARE_TURN_KEY_API_TOKEN` |
| monday.com | Key | Tasks on the Studio calendar | `MONDAY_API_TOKEN` |
| Etherbranch | Keys | University sessions and attempts mirrored to the learning platform | See `docs/etherbranch.md` |
| MusicBrainz | Open data | IT Discography, the IT Library, catalog lookup | Nothing |
| Spotify | Client credentials (optional) | Catalog search and links only; never for training | Spotify client id and secret |

## Dropbox

1. Create an app at the Dropbox developer console: Scoped access, Full Dropbox.
2. Permissions: `account_info.read`, `files.metadata.read`, `files.content.read`, `files.content.write`, `sharing.read`, `sharing.write`.
3. Redirect URIs: `https://studio.lonelyrecords.com/api/integrations/dropbox/callback` and `https://it.lonelyrecords.com/api/integrations/dropbox/callback`. An app set up before the Office became the Studio needs the `studio.` one added.
4. Save the app key and secret; then **Connect Dropbox** from the Studio or IT with the label's shared Dropbox account.

Uploads go browser → site → Dropbox in one request (up to 150 MB per file).

## Stripe

Create a **restricted key** with *Read* on Balance, Charges, Payouts and Balance transactions. Revenue is grouped by `metadata.source` on each charge when present (`demo`, `store`, `streaming`, `sync`). For paid demo submissions, create a $5.00 Payment Link and save its URL as `DEMO_PAYMENT_URL`; the site adds the submitter's email and submission id so each payment matches a row.

## Plaid

Start in **sandbox** (`PLAID_ENV=sandbox`; any bank, user `user_good`, password `pass_good`). For real banks request Production access for Transactions, switch the secret and `PLAID_ENV=production`, and register `https://bank.lonelyrecords.com/accounts` as a redirect URI for OAuth banks. Until something is connected, the Bank can show a labelled sample layout (`?preview=sample`).

## The Mac mini

The Mac mini only calls out to the Worker; it holds no database or cloud credentials. Expose its agent port through Cloudflare Tunnel (or Tailscale Funnel) and set `MAC_MINI_AGENT_URL` to that HTTPS address. Never expose it without the token. The chat worker needs no public address at all. Contract: `docs/mac-mini-agent.md`.
