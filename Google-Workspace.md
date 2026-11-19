# Google Workspace

One Google Cloud project serves four things:

1. **"Continue with Google"** on every portal's sign-in screen.
2. **The Workspace data connection**, connected once for the label from IT > Integrations: Drive, Gmail and Calendar for Bank and IT, plus Meet and Chat.
3. **The YouTube Data API** for the public YouTube page.
4. **Drive, Meet and Chat on the site**: Drive folders copied into the Locker, Studio Meet rooms on Google Meet, team channels mirrored to Google Chat spaces.

The site talks to Google directly; there is no middleman service.

## Set it up

### 1. The project

Google Cloud console > IAM & Admin > Create a project (for example `lonely-records`), under the label's Workspace organisation once it exists.

### 2. Enable the APIs

APIs & Services > Library, or from a terminal signed in to the project's account:

```bash
gcloud services enable drive.googleapis.com meet.googleapis.com chat.googleapis.com \
  gmail.googleapis.com calendar-json.googleapis.com admin.googleapis.com youtube.googleapis.com \
  --project <project-id>
```

| API | Used by |
| --- | --- |
| Google Drive API | Drive into the Locker; Bank and IT documents |
| Google Meet REST API | Studio Meet rooms on Google Meet |
| Google Chat API | Team channels mirrored to Google Chat |
| Gmail API | Bank: read-only invoice and receipt search |
| Google Calendar API | IT: bookings |
| Admin SDK API | IT: the Workspace user directory, read-only |
| YouTube Data API v3 | The public YouTube page (an API key) |

### 3. Configure the Chat app

The Chat API refuses every call until its **Configuration** page is filled in, even when the site acts as a person rather than a bot: APIs & Services > Google Chat API > Configuration. Give it the app name (Lonely Records), an avatar URL and a description. Interactive features can stay off. Google Chat only works for **Workspace accounts**, not personal Gmail.

### 4. OAuth consent screen

- User type **Internal** once the Workspace exists (External with your account as a test user until then).
- App name Lonely Records, a support email, authorized domain `lonelyrecords.com`.
- Scopes, which IT > Integrations also lists:

| Scope | For |
| --- | --- |
| `openid`, `email`, `profile` | Sign-in |
| `drive.readonly` | Browse Drive and copy files into the Locker |
| `gmail.readonly` | Bank receipts and invoices |
| `calendar.readonly` | Bookings |
| `admin.directory.user.readonly` | The Workspace user directory |
| `meetings.space.created` | Create a Google Meet space per Studio room |
| `chat.spaces.readonly` | List the Chat spaces to link |
| `chat.messages.create` | Post team chat messages into a linked space |

`drive.readonly` and the Gmail scope are restricted scopes: with an **Internal** app they need no Google verification.

### 5. OAuth client

Credentials > Create credentials > OAuth client ID > Web application. Add every redirect URI the Google Workspace card on IT > Integrations lists:

```
https://lonelyrecords.com/auth/google/callback                 sign-in on every portal
https://it.lonelyrecords.com/api/integrations/google/callback  the Workspace connection
https://bank.lonelyrecords.com/api/integrations/google/callback
```

(plus the `localhost` ones for development). Save the client ID and secret as the `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` Worker secrets, from a terminal or IT > Keys and deploys.

### 6. Domain sign-in (optional)

`GOOGLE_WORKSPACE_DOMAIN=lonelyrecords.com` lets people on the domain sign in without an invite; `GOOGLE_WORKSPACE_DEFAULT_PORTALS=studio,bank` gives them portals on first sign-in. Anyone else still needs an invite.

### 7. Connect

IT > Integrations > **Connect Google Workspace** and approve. A connection made before Meet and Chat were added needs **Reconnect** to grant their scopes. The **Google Workspace APIs** card shows each API as *Ready*, *Reconnect* (scopes missing) or *Not connected*.

## Using it

### Google Drive into the Locker

IT > Integrations > Google Workspace APIs > **Google Drive into the Locker**:

1. Browse My Drive and shared drives; open the folder you want.
2. Choose the Locker folder (by default `Drums/<folder name>`).
3. **Copy folder**: every file under it, sub-folders included, is copied into the Locker (R2) with a progress bar. Failures are listed by file.

Drive stays the backup; the Locker is what the Studio and the Mac mini read. Google Docs, Sheets and Slides have no file to copy and are skipped. Very large folders are planned up to 2,000 files at a time; copy their sub-folders one by one for the rest. Copying again overwrites files with the same path.

### Google Meet rooms

Set `MEET_PROVIDER=google` in IT > Keys and deploys. Each Studio Meet room (#general, #studio, #releases, #a&r and the others) gets one Google Meet space the first time someone joins, stored so everyone in the room gets the same link. **Join** opens it in a new tab. Workspace members join directly; anyone else asks to be let in. If Google refuses (API off, scope missing), the room falls back to the built-in call and says why.

### Google Chat

IT > Integrations > Google Workspace APIs > **Team chat into Google Chat**: pick a Google Chat space for each Studio channel. From then on every message posted in that channel on the site is also posted to the space:

- after the site has answered, so it never slows the chat down;
- as `*Name*: message`, with mentions turned into names and a note when files were attached;
- threads kept together (a reply on the site is a reply in Chat);
- as the account that connected Workspace (Google shows that account as the sender).

Messages written in Google Chat do not come back to the site.

## Where it is in the code

| Piece | File |
| --- | --- |
| Sign-in | `components/portal/login-form.tsx`, `lib/actions/auth.ts`, `lib/google-signin.ts`, `app/auth/google/callback/route.ts` |
| Workspace connection | `app/api/integrations/[provider]/{connect,callback,disconnect}/route.ts`, `lib/integrations/*` |
| Drive, Meet and Chat calls | `lib/google/workspace.ts`, `app/api/google/[action]/route.ts` |
| The IT card | `components/portal/it/google-workspace-board.tsx` |
| Google Meet rooms | `lib/meet/providers.ts`, `components/portal/meet/meet-context.tsx` |
| Chat mirror | `app/api/team/[action]/route.ts` |
| Tables | `migrations/0015_google_workspace.sql` (`team_channels.google_chat_space`, `google_meet_spaces`) |
