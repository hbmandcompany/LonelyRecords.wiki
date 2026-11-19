# Portals

Five private portals, each on its own subdomain of the same Worker. People sign in with **Google** or an **email and password**; there are no usernames and nobody can sign up on their own. One sign-in covers every portal the person may open.

| Portal | Address | What it is for |
| --- | --- | --- |
| **Studio** | `studio.lonelyrecords.com` | Sessions, files, the Typewriter chat, team chat and Meet, University, the Locker, models, Logic Pro on the Mac mini. See [[Studio]] |
| **IT** | `it.lonelyrecords.com` | Website operations, integrations, datasets, styles, genres, research, the IT Library, and the networks trained on the Mac mini. See [[IT Portal]] |
| **Admin** | `admin.lonelyrecords.com` | People and access; careers postings |
| **Bank** | `bank.lonelyrecords.com` | Revenue (Stripe), bank accounts and balances (Plaid), transactions, payouts and targets |
| **Agency** | `agency.lonelyrecords.com` | Design software and AI asset generation on the label workstation; the Locker |

The Studio's old address, `office.lonelyrecords.com`, redirects to `studio.` (permanently, 308).

## Access

- Each account has a list of **portals**. An admin sets it in Admin > People and access.
- A **superadmin** can open every portal.
- People on the allowed Google Workspace domain can sign in with Google without an invite. `GOOGLE_WORKSPACE_DEFAULT_PORTALS` (for example `studio,bank`) gives them portals on first sign-in; otherwise they land on *No access* until an admin grants it.
- Every portal has `/login`, `/no-access` and its dashboard. Signed-out visitors go to `/login`; people without access go to `/no-access`.

## Admin

- **People and access**: invite people by email (they get a link to choose a password), set their portals, promote or remove them.
- **Careers**: job postings shown on `careers.lonelyrecords.com`, stored in D1.

## Bank

- **Overview**: revenue, balances, payouts and targets.
- **Accounts**: bank accounts linked through Plaid Link.
- **Transactions**: transactions from Plaid, receipts and invoices found in Gmail (read-only) through the Google Workspace connection.
- Stripe provides demo fees, store orders and payouts. Without keys, the Bank runs in a clearly labelled sample mode.

## Agency

- **Workstation**: design software on the label workstation (remote apps on the Mac mini).
- **AI assets**: image, video and audio generation jobs (`flux-schnell`, `sdxl`, `musicgen`, `ltx-video`) run by whatever tools are installed on the Mac mini.
- **Locker**: the shared drive.

## The Locker

A shared drive on R2: folders, drag and drop, previews, grid and list views, resumable uploads for large files. Studio, Agency and IT share the `locker` bucket; IT's datasets and model checkpoints are in the separate `datasets` bucket. Typewriter's beats land in `Typewriter/Beats/`, and Drive imports wherever you choose (drum kits under `Drums/` by default).
