# Studio

`studio.lonelyrecords.com`: where the label makes music and works together. (It was called the Office and lived at `office.lonelyrecords.com`; that address redirects here.)

| Page | What it is |
| --- | --- |
| **Home** | The team's day: team chat, the label calendar, Meet rooms |
| **Studio** | A browser music editor: tracks, an add-track menu, a sound library browser, knobs, loops dropped in from the chat, recorded takes |
| **Files** | The label's Dropbox: sessions, bounces and stems, with a discussion thread per file |
| **University** | Music theory and ear-training drills, graded, with progress tracked |
| **Locker** | The shared drive on R2 (beats, exports, drum kits) |
| **Models** | Networks trained in IT, and generation from them into the Locker |
| **Workstation** | Logic Pro on the Mac mini, opened remotely |
| **Settings** | Your account |

And on every page: **the Typewriter chat dock**. See [[Typewriter Chat]].

## Team chat

On Studio Home:

- **Channels**: #general, #studio, #releases, #a&r by default, and any the team creates. Topics, pins, threads, reactions, mentions, unread counts, search.
- **Direct messages** between people.
- **File discussions**: one thread per Dropbox file, opened from Files.
- **Files in messages**: attach from the Locker or Dropbox.
- **Google Chat mirror**: a channel can be linked to a Google Chat space in IT > Integrations; every message posted on the site is then posted there too, threads kept together. See [[Google Workspace]].

## Calendar

The label calendar on Studio Home: events the team adds (releases, sessions, deadlines) and tasks from monday.com when that integration is configured.

## Meet

Live audio and video rooms, one per channel, the way a Slack huddle hangs off a channel.

- The **rooms badge** on the chat card shows who is in a call.
- **Joining** turns the chat card into the meeting: grid or spotlight, pin a tile, active-speaker ring, mute (⌘D), camera (⌘E), screen sharing, raise a hand, reactions, in-call messages (posted to the channel), the people list, and microphone and camera choice.
- **Go back**, or opening any other Studio page, keeps the call going and floats the person talking in a **portrait window, like a phone's picture in picture**:
  - drag it anywhere; let go and it glides to the nearest corner, carried by how fast you threw it;
  - throw it past the left or right edge and it tucks against the screen edge with a tab; tap the tab to bring it back;
  - double-click switches between small and large;
  - tap or hover for mute, open the meeting, and leave.

### Getting in: the waiting room

Calls happen inside the Studio, never through an outside link.

- **An empty room**: the first person to join starts the call.
- **A call already going**: you **knock**. Everyone in the call sees "*name* wants to join #room" with **Let in** and **Not now**, on whatever Studio page they are on. You see "Asking to join" until someone answers; the camera and microphone open only once you are in. If nobody lets you in you are told, and you can knock again.
- **Invited**: anyone in the call can open **People > Invite to the call** and invite a teammate. The teammate gets a **Join** notice wherever they are in the Studio and walks straight in, without knocking, for the next hour.
- **Dropped connection**: someone whose connection dropped gets back in without knocking for a few minutes. Someone who pressed Leave knocks again.

Calls run directly between browsers (WebRTC), good for about 4 to 6 people, with Cloudflare's relay for strict networks.

## Files (Dropbox)

The label's Dropbox, browsed in the Studio: sessions, bounces and stems, previews and downloads, uploads, and a discussion thread per file. Connected once for the label in IT > Integrations. The label-catalog training reads sessions from here (read-only) when IT runs it.

## University

Graded drills in music theory and ear training, with progress kept per person: note reading, meter, key signatures, scales, intervals (written and by ear), triads and seventh chords, chord symbols, chords and progressions by ear, Roman numeral analysis, figured bass, part writing (add alto and tenor, harmonize a melody), cadences, six-four chords, phrases and periods, counterpoint, embellishing tones, resolving V7 and seventh chords, secondary functions, pivot chords and modulation, mode mixture, the Neapolitan and augmented sixths, enharmonic reinterpretation, voice-leading distance, modes and pitch-class sets. Answers are written on a staff or an SATB editor, or played and heard. Sessions and attempts can be mirrored to Etherbranch, the learning platform, when it is configured.

The drills are the same theory the engine uses (see [[Music Theory for Producers]]), so a producer who works through them can ask the chat for exactly what they hear: "a Neapolitan before the cadence", "end on a deceptive cadence", "second species counter-melody".

## Workstation

Opens Logic Pro on the label Mac mini through remote desktop, so the team can work in the studio's own sessions from anywhere. Typewriter's Logic Pro Scripter export plays a loop's voice in time with the project.
