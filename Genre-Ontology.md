# Genre ontology

The engine knows **63 genres**, organised as families, genres and subgenres. Each one points at a preset or a blend of presets from [[Styles Reference]], and carries the conventions a producer would expect. Conventions are **hypotheses about the genre**, never facts about a particular song: the system never claims a reference song's BPM or key unless it measured it or a source states it.

The list lives in `typewriter/intel/data/genres.json` and in the `genre_taxonomy` table, and it can grow: people and the research agent propose genres in IT > Genres. A proposal is invisible to the engine, and never a training label, until someone approves it.

Hybrids are weights: "trap-influenced R&B" is R&B 0.65 + trap 0.35; "pop with drill percussion" is pop 0.65 + drill 0.35.

**Where these are used.** The genre list drives the songwriter (IT > Compose), the research agent, the genre-aware Monte Carlo and the genre classifiers. The Studio chat reads style words more simply: each name maps to the nearest of the 23 presets ("future bass" and "dubstep" give EDM, "garage" gives house, "melodic trap" gives trap, "chillhop" gives lo-fi). To get a subgenre's blend in the chat, write it with the percentage before each style ("60% edm 40% trap") or save it in IT > Styles under the subgenre's name.

## Pop (`pop`)

Preset: `pop`. Aliases: pop music, mainstream pop.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Dance-pop | genre | `dancepop` | **115–128 BPM**; drums: four on the floor with claps on 2 and 4; bass: pulsing eighths; instruments: synth stabs, plucks, pads; form: intro → verse → pre-chorus → chorus → verse → pre-chorus → chorus → bridge → chorus → outro; moods: euphoric |
| Synth-pop | genre | `synthpop` | **100–125 BPM**; drums: straight backbeat, gated snare; bass: arpeggiated eighths; instruments: analog synths, arpeggios, pads |
| Electronic pop | genre | `dancepop:0.5+synthpop:0.5` | **100–128 BPM** |
| Hyperpop | genre | `hyperpop` | **140–180 BPM**; drums: fast, distorted, trap-derived; bass: distorted 808; vocals: pitched-up, heavy autotune; moods: manic, playful |
| Alternative pop | genre | `pop:0.6+altrnb:0.4` | **80–120 BPM**; moods: moody, introspective |
| Indie pop | genre | `pop:0.7+lofi:0.3` | **90–130 BPM**; instruments: guitars, drum machine, soft synths |
| K-pop | genre | `dancepop:0.6+hiphop:0.4` | **95–130 BPM**. Section-hopping pop; expect genre changes between sections. |
| Pop rap | genre | `pop:0.5+trap:0.5` | **85–110 BPM** |

## Hip-hop (`hip-hop`)

Preset: `hiphop`. Aliases: hip hop, hiphop, hip-hop music.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Rap | genre | `hiphop` | vocals: rap. Vocal-first: the beat leaves space for dense rap phrasing. |
| Trap | genre | `trap` | **130–170 BPM**; half-time; drums: half-time snare on 3, syncopated kicks; hats: sixteenths with rolls and triplets; bass: 808 with glides; harmony: minor loops, 1-2 chords; instruments: 808, bells, plucks, pads; form: intro → hook → verse → hook → verse → hook → outro; vocals: rap, melodic rap, ad-libs; moods: dark, menacing, triumphant. Rap trap (gangsta rap lineage), not EDM trap. |
| Gangsta rap | genre | `hiphop:0.6+trap:0.4` | **85–100 BPM** |
| Melodic trap (parent: Trap) | subgenre | `trap:0.7+rnb:0.3` | **130–160 BPM**; half-time; vocals: melodic rap, autotune; moods: melancholic |
| Plugg (parent: Trap) | subgenre | `trap:0.7+rnb:0.3` | **140–165 BPM**; instruments: bright synth leads, soft pads |
| Rage (parent: Trap) | subgenre | `trap:0.7+edm:0.3` | **150–170 BPM**; instruments: supersaw leads, distorted 808 |
| Drill | genre | `drill` | **138–146 BPM**; half-time; drums: snare on 3 with off-grid snares, sliding kick patterns; hats: triplet and swung hats; bass: sliding 808; harmony: minor, harmonic minor; form: intro → hook → verse → hook → verse → hook → outro; vocals: rap; moods: dark, aggressive |
| UK drill (parent: Drill) | subgenre | `drill` | **138–145 BPM** |
| Brooklyn drill (parent: Drill) | subgenre | `drill` | **140–150 BPM** |
| Chicago drill (parent: Drill) | subgenre | `drill:0.6+trap:0.4` | **60–72 BPM**; half-time |
| Boom bap | genre | `boombap` | **84–96 BPM**; swing 0.15; drums: punchy kick and snare backbeat, swung; bass: sampled or upright; instruments: samples, chops, vinyl texture |
| Lo-fi hip-hop | genre | `lofi` | **68–90 BPM**; swing 0.18; moods: calm, nostalgic |

## R&B (`rnb`)

Preset: `rnb`. Aliases: r&b, rnb, r and b, rhythm and blues.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Contemporary R&B | genre | `rnb` | **60–100 BPM** |
| Alternative R&B | genre | `altrnb` | **60–95 BPM**; half-time; instruments: washed synths, sparse drums, reverb; moods: hazy, nocturnal |
| Trap soul (parent: R&B) | subgenre | `rnb:0.6+trap:0.4` | **60–80 BPM**; half-time |

## Contemporary electronic music (`electronic`)

Preset: `edm`. Aliases: electronic, electronic music, dance music, dance, club music.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| EDM | genre | `edm` | **124–132 BPM**; drums: four on the floor, snare rolls in builds; instruments: supersaws, risers, impacts; form: intro → build → drop → breakdown → build → drop → outro; moods: euphoric, energetic |
| Big room (parent: EDM) | subgenre | `edm` | **126–130 BPM** |
| Future bass (parent: EDM) | subgenre | `edm:0.6+trap:0.4` | **140–160 BPM**; half-time; instruments: wobbling supersaw chords, vocal chops |
| Dubstep (parent: EDM) | subgenre | `edm:0.6+drill:0.4` | **138–150 BPM**; half-time; bass: wobble and growl bass |
| House | genre | `house` | **118–128 BPM**; drums: four on the floor, clap on 2 and 4, offbeat open hats; bass: offbeat or rolling bass; form: intro → groove → breakdown → drop → groove → outro; moods: groovy |
| Deep house (parent: House) | subgenre | `deephouse` | **118–124 BPM**; harmony: minor sevenths and ninths; instruments: warm pads, rhodes, sub bass; moods: warm, late-night |
| Tech house (parent: House) | subgenre | `techhouse` | **124–128 BPM**; bass: rolling, percussive bass; harmony: minimal; instruments: percussion, vocal shots |
| Afro house (parent: House) | subgenre | `afrohouse` | **118–124 BPM**; drums: four on the floor with layered African percussion |
| Progressive house (parent: House) | subgenre | `house:0.5+edm:0.5` | **124–130 BPM** |
| UK garage (parent: House) | subgenre | `house:0.6+rnb:0.4` | **130–138 BPM**; swing 0.2; drums: 2-step skipping kicks |
| Techno | genre | `techno` | **125–140 BPM**; drums: relentless four on the floor, offbeat hats; bass: rumble or sub; harmony: minimal, one-chord or none; form: intro → groove → break → peak → groove → outro; moods: hypnotic, dark |
| Melodic techno (parent: Techno) | subgenre | `techno:0.6+edm:0.4` | **120–126 BPM** |
| Hard techno (parent: Techno) | subgenre | `techno` | **140–160 BPM** |
| Jersey club | genre | `house:0.5+trap:0.5` | **130–145 BPM**; drums: kick triplet bursts, bed-squeak samples |

## Latin (`latin`)

Preset: `reggaeton`. Aliases: latin music, música latina, urbano latino, urbano.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Latin pop | genre | `latinpop` | **90–110 BPM**; drums: light dembow or pop backbeat |
| Reggaeton | genre | `reggaeton` | **88–100 BPM**; drums: dembow: kick on every beat, snare on the and-a; bass: sub following the kick |
| Moombahton (parent: Latin) | subgenre | `reggaeton:0.6+house:0.4` | **105–112 BPM** |
| Dembow (parent: Latin) | subgenre | `reggaeton` | **115–125 BPM** |

## African and diaspora pop (`african`)

Preset: `afrobeats`. Aliases: african pop, afro.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Afrobeats | genre | `afrobeats` | **95–116 BPM**; drums: syncopated kick, rim/log patterns, shakers; bass: melodic groove bass; vocals: sung, call and response; moods: joyful, sensual |
| Afrobeat (1970s) | genre | `afrobeats:0.6+boombap:0.4` | **100–130 BPM**; instruments: horns, interlocking guitars, polyrhythmic percussion. Fela-style big-band afrobeat; distinct from 2010s afrobeats. |
| Amapiano | genre | `amapiano` | **108–115 BPM**; drums: sparse kick, shakers, offbeat percussion; bass: log drum bass; instruments: log drum, jazzy piano, pads |
| Dancehall | genre | `reggaeton:0.6+afrobeats:0.4` | **90–105 BPM** |

## Soul (`soul`)

Preset: `neosoul`. Aliases: soul music.

| Genre | Level | Preset or blend | Conventions |
| --- | --- | --- | --- |
| Neo-soul | genre | `neosoul` | **70–95 BPM**; swing 0.12 |
| Contemporary soul | genre | `neosoul:0.6+pop:0.4` | **70–105 BPM** |

## Experimental contemporary production (`experimental`)

Preset: `pop:0.5+ambient:0.5`. Aliases: experimental, experimental pop, avant-pop, leftfield.

No named genres under it yet; requests in this family use the family preset.

## Ambient (`ambient`)

Preset: `ambient`. Aliases: ambient music, atmospheric, soundscape, cinematic.

No named genres under it yet; requests in this family use the family preset.

## Rock (`rock`)

Preset: `pop`. Aliases: rock music, punk, alternative rock.

No named genres under it yet; requests in this family use the family preset.

## Jazz (`jazz`)

Preset: `neosoul`. Aliases: jazz music, new orleans.

No named genres under it yet; requests in this family use the family preset.

## Blues (`blues`)

Preset: `neosoul`. Aliases: blues music.

No named genres under it yet; requests in this family use the family preset.

## Country (`country`)

Preset: `pop`. Aliases: country music.

No named genres under it yet; requests in this family use the family preset.

## Folk (`folk`)

Preset: `pop`. Aliases: folk music, singer-songwriter.

No named genres under it yet; requests in this family use the family preset.

## Instrumental (`instrumental`)

Preset: `ambient`. Aliases: instrumental music.

No named genres under it yet; requests in this family use the family preset.

## International (`international`)

Preset: `afrobeats`. Aliases: world music, middle eastern.

No named genres under it yet; requests in this family use the family preset.

