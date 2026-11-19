# Lonely Records

Lonely Records is an independent record label. This wiki covers its website ([lonelyrecords.com](https://lonelyrecords.com)), the five private portals the team works in, and **Typewriter**, the label's own music engine that writes loops, full beats and type beats in rap, pop, EDM, R&B and more.

It is written for three kinds of reader:

- **Producers and artists** using the Studio and its chat to make music: start at [[Typewriter Chat]], [[Full Beats and Type Beats]] and the genre guides.
- **The label team** running the business side: [[Portals]], [[Studio]], [[IT Portal]], [[Google Workspace]].
- **Engineers** working on the code: [[Architecture]], [[Getting Started]], [[Deployment and Operations]], [[Composer Network]], [[Training Guide]].

## What the system does

| You want to | Where | Read |
| --- | --- | --- |
| Get an 8-bar loop in a key, tempo and style | Studio chat | [[Typewriter Chat]] |
| Get a full beat to rap or sing on (MP3, WAV, MIDI, stems) | Studio chat | [[Full Beats and Type Beats]] |
| Get a beat in the style of an artist ("a Lil Durk type beat") | Studio chat | [[Full Beats and Type Beats]] |
| Learn how a genre is built: tempo, drums, 808s, chords, form | This wiki | [[Rap and Hip-Hop Production]], [[Pop Production]], [[EDM and Dance Production]], [[RnB Soul Afro and Latin Production]] |
| See every style the engine knows, with its drum grid | This wiki | [[Styles Reference]], [[Genre Ontology]] |
| Program drums, use drum kits and samples | This wiki and the Locker | [[Drum Programming and Samples]] |
| Understand chords, scales and progressions for modern music | This wiki | [[Music Theory for Producers]] |
| Train the network on the label's own sessions | IT > Intelligence | [[Training Guide]], [[Music Intelligence]] |
| Share files, meet, chat, plan releases | Studio | [[Studio]] |
| Connect Google Drive and Chat | IT > Integrations | [[Google Workspace]] |
| Hold a call; let people in or invite them | Studio Home | [[Studio]] |

## The pieces

```
lonelyrecords.com  ─┐
studio.  it.        │     one Cloudflare Worker          the label's Mac mini
bank.  admin.       ├──▶  D1 database · R2 files   ◀──▶  Typewriter: compose, train,
agency.  press.     │     KV · Browser Run              render, research (PyTorch on
store.  careers.   ─┘     (all on Cloudflare)            Apple silicon, Ollama)
```

- **The website** is a Next.js app (App Router, TypeScript, Tailwind) running on Cloudflare Workers, with D1 for data and R2 for files. Nothing runs on Vercel or Supabase.
- **The portals** (Studio, IT, Bank, Admin, Agency) are subdomains of the same Worker, with one sign-in across all of them.
- **Typewriter** runs on the label's Mac mini. It takes jobs from queues the website keeps in D1, writes the music, trains the networks and puts results back into R2. It never holds database or cloud credentials, only a shared token.

## Genres covered

Typewriter writes **23 styles** and understands **63 named genres and subgenres**, including:

- **Rap and hip-hop:** trap, melodic trap, plugg, rage, drill (UK, Brooklyn, Chicago), boom bap, gangsta rap, pop-rap, lo-fi hip-hop.
- **Pop:** pop, dance-pop, synth-pop, electropop, hyperpop, K-pop, indie and alternative pop, Latin pop.
- **EDM and dance:** EDM, big room, future bass, dubstep, house, deep house, tech house, afro house, progressive house, UK garage, techno, melodic and hard techno, Jersey club.
- **R&B and soul:** contemporary R&B, alternative R&B, trap soul, neo-soul.
- **African, Caribbean and Latin:** afrobeats, afrobeat, amapiano, dancehall, reggaeton, dembow, moombahton.
- **Atmospheric:** ambient.

Classical harmony books are part of the training too. They teach voice leading and cadences, which keep a melody singable in any genre. The genre-aware evaluation still judges a trap beat as a trap beat, not as a chorale. See [[Likeability and Monte Carlo]].

## Ground rules

- Typewriter writes **original notes**. An artist's name sets a style, never a copy: no melodies, samples or vocals are taken from anyone, and **no voice is imitated or cloned**.
- Models learn only from **authorized material**: the label's own sessions, openly licensed datasets, public-domain scores, and books the label has the right to use. See [[Rights and Licensing]].
- "Trap" means rap trap, the gangsta-rap lineage, not EDM trap.

## Repositories

- **Website and portals:** this repository.
- **Typewriter** (the Mac mini service): a separate repository. Its README covers installation and the engine in depth; this wiki summarises it.
