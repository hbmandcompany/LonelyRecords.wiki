# FAQ

## Making music

**Can I sell or release beats Typewriter makes?**
The notes are original and the sounds are synthesized with no samples, so the beats carry no third-party rights from the engine. Lyrics are new text from a local model; review them like any co-writer's. If you replace the sounds with your own kits, the kits' licences apply. See [[Rights and Licensing]].

**I asked for "dark R&B" and got a major key.**
Mood words set a feel (darkness, energy) and lean the writing, but do not force a scale. Say "minor" or name the key: "dark R&B in F# minor".

**How do I get a blend with exact shares?**
Put the percentage before each style: "70% trap 30% R&B". "Trap x pop" and "R&B with drill drums" give 50/50. Or save the blend by name in IT > Styles and use the name.

**I asked for future bass / UK garage and it sounds like EDM / house.**
In the chat a subgenre's name maps to the nearest preset. Ask for its blend ("60% edm 40% trap" for future bass) or save it in IT > Styles. See [[Genre Ontology]].

**Why does the beat have no vocals?**
By design: nothing sings or raps, and no voice is imitated. Verses leave room for a real artist.

**Can it make a beat exactly like a specific song?**
No. It makes original music in an artist's or genre's style. It does not reproduce songs.

**The sounds are not what I would finish with.**
Take the **Stems and MIDI** zip: drums are on General MIDI notes and the 808 is its own MIDI part, so your kit and your 808 drop straight on. See [[Drum Programming and Samples]].

**How long is a full beat?**
About two to three minutes depending on tempo (72 bars). Ask for "3 minutes" to stretch it.

**Can I get a whole song with pre-chorus and bridge, or an EDM build and drop?**
The songwriter in IT > Compose writes full songs in each genre's form. The chat's full beats use the type-beat form.

**What do the likeability numbers mean?**
How 2,000 simulated listeners responded to the loop on repeat: a model of taste, used to pick between candidates. They do not predict streams. See [[Likeability and Monte Carlo]].

## Training

**Training keeps stopping halfway. Do we need a cloud GPU (Lambda Labs and the like)?**
No. The models are small (the Composer is about 5 million parameters) and a full fine-tune takes about 10–13 minutes on the Mac mini. Runs that stop halfway were usually started from a terminal session that then ended. Queue training from IT so the Mac mini's training worker runs it. See [[Training Guide]].

**How do we teach it the label's sound?**
Put sessions (stems and MIDI) in Dropbox `Sessions/<song>/`, then IT > Intelligence > Label catalog: Scan, review each song, then Retrain everything.

**Will a bad training run break the chat?**
No. A new Composer replaces the live one only if it does at least as well on the same 80 briefs; otherwise it is kept as a candidate. Replaced models are archived.

**Do drum samples help training?**
Not the pattern models: a one-shot has no rhythm. Drum patterns (MIDI, or drum stems the label-catalog job transcribes) do. Samples matter for how renders sound.

## Files and integrations

**Where should drum kits live?**
In Google Drive as the backup, copied into the Locker (R2) for use: IT > Integrations > Google Drive into the Locker. See [[Drum Programming and Samples]].

**Does the Locker keep old versions of files?**
No. Overwriting or deleting a file in the Locker (R2) is final. Keep originals in Drive or Dropbox.

**How do people get into a call?**
The first person in a room starts the call. After that, people knock and someone in the call lets them in, or someone in the call invites them and they walk straight in. Nothing opens outside the Studio; Google Meet is not used because it only works as an outside link.

**I knocked and nothing happens.**
Someone in the call has to press Let in. The notice shows on every Studio page they have open, within a few seconds.

**Messages from Google Chat do not show up on the site.**
The mirror goes one way, site to Google Chat.

**The Google Workspace card says "Reconnect".**
The connection was made before the Drive or Chat scopes were added. Press Reconnect Google Workspace and approve.

**Google Chat says the app is not configured.**
Fill in the Chat API's Configuration page in the Cloud console (name, avatar, description). Chat also needs a Workspace account. See [[Google Workspace]].

## The system

**Does anything run on Vercel or Supabase?**
No. Everything is on Cloudflare: Workers, D1, R2, KV, Browser Run, Email Service. The heavy music work runs on the label's Mac mini.

**Is the Mac mini exposed to the internet?**
Only its agent port, through a tunnel and behind a token, for remote features. The chat and training workers only call out to the Worker.

**Where did the Office go?**
It is the Studio now, at `studio.lonelyrecords.com`; the old `office.` address redirects.
