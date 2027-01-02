# Recorded sounds: credits and licences

Flyby Sydney's footsteps (`foley/`, and `steps/`, which plays where `foley/` cannot) are made from these recordings. Every one is released under
**Creative Commons CC0 1.0** (public domain dedication, https://creativecommons.org/publicdomain/zero/1.0/).
Credit is not required. We give it anyway.

| Files | Source | Author | Licence |
|---|---|---|---|
| `steps/stone-left.*`, `steps/stone-right.*` | Fantozzi's Footsteps (Grass/Sand & Stone): `Fantozzi-StoneL1`–`L3` (left foot), `Fantozzi-StoneR1`–`R3` (right foot), from the FLAC originals. https://opengameart.org/content/fantozzis-footsteps-grasssand-stone | Fantozzi (submitted by qubodup) | CC0 1.0 |
| `steps/sand-left.*`, `steps/sand-right.*` | Fantozzi's Footsteps (Grass/Sand & Stone): `Fantozzi-SandL1`–`L3` (left foot), `Fantozzi-SandR1`–`R3` (right foot), from the FLAC originals. https://opengameart.org/content/fantozzis-footsteps-grasssand-stone | Fantozzi (submitted by qubodup) | CC0 1.0 |
| `steps/concrete.*`, `steps/grass.*`, `steps/wood.*` | Impact Sounds 1.0: `footstep_concrete_000`–`004`, `footstep_grass_001`–`002`, `footstep_wood_000`–`004`. https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `steps/board.*` | Impact Sounds 1.0: `impactWood_light_000`–`004`. https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `steps/carpet.*` | Impact Sounds 1.0: `footstep_carpet_000`, `001`, `003` (the pack's `002` and `004` repeat `001` and `003`). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `steps/grains.*` | Water Splash and sand footsteps: `sand_footsteps_0.mp3` (8 of its 13 steps). https://opengameart.org/content/water-splash-and-sand-footsteps | Peludo | CC0 1.0 |
| `steps/wet.*` | Water Splash and sand footsteps: `splash1_0.wav`, `splash2_0.wav` (the first 90 ms of five hits). https://opengameart.org/content/water-splash-and-sand-footsteps | Peludo | CC0 1.0 |
| `foley/hard.*` (walk: heel, forefoot, push; run; scuffs; one of three landings) | `footstep_concrete_walking_running_scuff_clean_concrete_dry_hard-001.wav`, from Freesound's high-quality preview. https://freesound.org/s/476697/ | EricsSoundschmiede | CC0 1.0 |
| `foley/hard.*` (two of three landings) | `Footsteps_Mountain_Boots_Rock_Sequence_Mono.wav`, from Freesound's high-quality preview. https://freesound.org/s/558812/ | Nox_Sound | CC0 1.0 |
| `foley/grass.*` | `Footsteps_Mountain_Boots_Grass_Mono.wav`, from Freesound's high-quality preview. https://freesound.org/s/556042/ | Nox_Sound | CC0 1.0 |
| `foley/sand.*` | `Footsteps_Mountain_Boots_Wet_Sand_Sequence_Mono.wav`, from Freesound's high-quality preview. https://freesound.org/s/564893/ | Nox_Sound | CC0 1.0 |
| `foley/deck.*` (walk: heel, forefoot) | `Footsteps - Wood Deck, Sneakers.WAV`, from Freesound's high-quality preview. https://freesound.org/s/399309/ | PMarcy | CC0 1.0 |
| `foley/deck.*` (run) | `Footsteps Running On Wooden Floor Fast Pace.wav`, from Freesound's high-quality preview. https://freesound.org/s/565713/ | ralph.whitehead | CC0 1.0 |
| `foley/cloth.*` | `Foley_Cloth_Movement_Jacket_96khz.wav`, from Freesound's high-quality preview. https://freesound.org/s/555307/ | Nox_Sound | CC0 1.0 |
| `foley/breath.*` | Breathless Man, sound no. 1103, from the WAV original. https://bigsoundbank.com/breathless-man-s1103.html | Joseph Sardin (BigSoundBank) | CC0 1.0 |
| `foley/wet.*` | The water under a step on wet ground: resynthesised from Water Splash and sand footsteps: `splash1_0.wav`, `splash2_0.wav` (above), with our own synthesis | Peludo | CC0 1.0 |
| `ui/found-chime.*` | Wind Chimes (Freesound pack 22415): `wind chimes - single 04.wav` (https://freesound.org/people/Anthousai/sounds/398496/) and `wind chimes - single 03.wav` (https://freesound.org/people/Anthousai/sounds/398492/), from Freesound's high-quality previews. | Anthousai | CC0 1.0 |

Peludo's page asks games that use the sounds to reference the author's itch.io page. That page is not linked
from the OpenGameArt entry (and the author's OpenGameArt profile could not be read on 21 Nov), so we credit Peludo
by name and link the OpenGameArt entry. Add the itch.io link here once it is known.

Fantozzi's takes come from Fantozzi's footstep pack on Freesound
(https://www.freesound.org/people/Fantozzi/packs/10338/, also CC0), as the OpenGameArt entry says. The carpet steps
(`steps/carpet.*`) and Peludo's grains (`steps/grains.*`) play only when a Fantozzi sand bank cannot be loaded
(sand's fallback). The concrete steps are the body under the stone steps, and on their own they are the fallback of
paving, road and stairs when a Fantozzi stone bank cannot be loaded.

Each `steps/` file holds one bank: the takes back to back, separated by silence. The takes are high-passed,
trimmed to the onset, faded and loudness-matched. Each bank is published as Ogg Opus (`.ogg`) and as AAC in MP4
(`.m4a`). The game uses the format the browser plays. The originals, the licence texts and the conversion script
are in `flyby-sydney-lab/audio-sources/` (not published), with the full CC0 1.0 legal code.

The walker's steps, clothes and breath are single events cut from these recordings: high-passed, trimmed to the onset, faded and
matched in loudness, the takes of a part within about 1.6 dB of each other; the highest peaks of some concrete takes are held down by
up to 2.2 dB. The steady noise was lowered in four of them (concrete, grass, wooden floor, breath). Two were drawn in tone: the boots
on rock towards the concrete's shoes, the wooden floor towards the outdoor deck. Grass, sand and the scuffs on concrete are low-passed
(3.5, 4.5 and 6.5 kHz), and the lowest notes of concrete, grass and sand are taken down. Freesound's WAV originals need a sign-in, so
those seven are made from the pages' high-quality previews. Every page gives CC0 1.0; credit is not required, we give it anyway.
These eight recordings and the script that cuts them are kept with the job's work files, not in the folder named above.

The "found it" chime (`ui/found-chime.*`, the first time you reach a place) is two tubes of Anthousai's wind
chimes, each a single hit recorded with a Tascam DR-40: the low tube (486 Hz) and the tube a major third above it
(604 Hz). Both pages give CC0 and ask for no credit. Freesound's WAV originals need a sign-in, so the bank is made
from the pages' high-quality MP3 previews, high-passed at 150 Hz, trimmed, faded and loudness-matched like the
steps (`flyby-sydney-lab/audio-sources/convert-chime.mjs`).

## The car (`car/`)

The car's doors, starter, kerbs, landings and crashes (`car/`) are made from these recordings, both released under
**Creative Commons CC0 1.0** (https://creativecommons.org/publicdomain/zero/1.0/). Credit is not required. We give
it anyway. The engine note, road roar, tyres, indicator and handbrake are synthesised.

| Files | Source | Author | Licence |
|---|---|---|---|
| `car/door.*` | Impact Sounds 1.0: `impactPlate_medium_000`, `002`, `003`, `004` (the door's thunk). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/latch.*` | Impact Sounds 1.0: `impactMetal_medium_001`, `002`, `004` (the latch). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/panel.*` | Impact Sounds 1.0: `impactPlate_heavy_000`, `001`, `002`, `004` (the body's weight). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/thud.*` | Impact Sounds 1.0: `impactPunch_medium_000`–`004` (a tyre's thud on a kerb). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/knock.*` | Impact Sounds 1.0: `impactGeneric_light_000`–`004` (the wheel's and the suspension's knock). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/boom.*` | Impact Sounds 1.0: `impactPunch_heavy_000`–`003` (a landing's and a crash's weight). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/crunch.*` | Impact Sounds 1.0: `impactMetal_heavy_000`–`004` (the bodywork meeting a wall). https://kenney.nl/assets/impact-sounds | Kenney (www.kenney.nl) | CC0 1.0 |
| `car/starter.*` | Car engine start 01: `generic_car_startengine.wav` (its cranking, cut after the 4th, 5th and 6th compression stroke). https://opengameart.org/content/car-engine-start-01 | looneybits | CC0 1.0 |

Each `car/` file holds one bank, made like the steps (high-passed, trimmed to the onset, faded, loudness-matched,
Ogg Opus and AAC in MP4) by `flyby-sydney-lab/audio-sources/convert.mjs`, where the originals and the licence texts
are kept.

## Luna Park's rides (`rides/`)

The carousel's band organ and the riders' screams at Luna Park (`rides/`) are made from these recordings, all released
under **Creative Commons CC0 1.0** (https://creativecommons.org/publicdomain/zero/1.0/), as each page stated on
25 Nov 2026. Credit is not required. We give it anyway. The coasters' roll and clatter, the chain lift, the launches,
the Hair Raiser and Volaré's chairs are synthesised.

| Files | Source | Author | Freesound ID | Licence |
|---|---|---|---|---|
| `rides/organ.*` | Large Band Organ at Carousel (Griffith Park merry-go-round): one strain (56.5 s) of its third song, "Over the Waves Waltz" (Juventino Rosas, 1888, public domain). The page names that song; the others are untitled and not used. https://freesound.org/people/CHallSmith/sounds/870752/ | CHallSmith | 870752 | CC0 1.0 |
| `rides/screams.*` (take 1) | scream ride start.aif. https://freesound.org/people/martian/sounds/19346/ | martian | 19346 | CC0 1.0 |
| `rides/screams.*` (takes 2 and 3) | coaster 01.aiff (roller coaster screams passes), 2.15–4.15 s and 35.4–37.4 s. https://freesound.org/people/martian/sounds/19344/ | martian | 19344 | CC0 1.0 |
| `rides/screams.*` (take 4) | SCB005_Rollercoaster001.wav (Santa Cruz Beach Boardwalk), 1.05–3.25 s. https://freesound.org/people/tec_studio/sounds/98182/ | tec_studio | 98182 | CC0 1.0 |

Three more CC0 recordings were downloaded with these, to judge the synthesised voices against, and are not in the
game: Rollercoaster ratchet.wav by esperar (171510), roller coaster field recording by Garuda1982 (535910), and funfair
France people passing by.wav by barkenov (406825).

The banks are made from the pages' high-quality MP3 previews (Freesound's originals need a sign-in) by
`flyby-sydney-lab/audio-sources/convert-rides.mjs`. The organ's strain is high-passed and its end crossfaded into the
music before its start, so it loops without a seam, followed by its first 3 s again. The screams are high-passed at
300 Hz, faded and loudness-matched. Each bank is published as Ogg Opus (`.ogg`) and as AAC in MP4 (`.m4a`), and the
game uses the format the browser plays. The previews themselves are not kept in the repository.

## Weather, Sydney harbour ambience, vehicles & tactile UI (`weather/`, `world/`, `vehicles/`, `ui/tactile.*`)

Added 24 Dec 2026 for the hybrid real-recording + procedural DSP audio overhaul. Every recording below was verified on
its source page as **Creative Commons CC0 1.0** (https://creativecommons.org/publicdomain/zero/1.0/) before conversion
by `flyby-sydney-lab/audio-sources/convert-premium.mjs`. Credit is not required; we credit every author anyway.

| Files | Source | Author | Licence |
|---|---|---|---|
| `weather/rain-light.*` | Regen in St Peter Salzburg (https://freesound.org/people/Marschal/sounds/870322/) | Marschal | CC0 1.0 |
| `weather/rain-heavy.*` | Heavy Rain Downpour (https://freesound.org/people/Alex_hears_things/sounds/812615/) | Alex_hears_things | CC0 1.0 |
| `weather/thunder.*` (take 1) | Thunderclap (https://freesound.org/people/Fission9/sounds/534023/) | Fission9 | CC0 1.0 |
| `weather/thunder.*` (take 2) | Booming Thunder in Distance (https://freesound.org/people/Fugeni/sounds/559804/) | Fugeni | CC0 1.0 |
| `weather/thunder.*` (take 3) | May Thunder (https://freesound.org/people/Ekirey/sounds/876040/) | Ekirey | CC0 1.0 |
| `world/harbour-lap.*` | Water_Lapping_Windy_Day_Gore_Creek_2.wav — Lane Cove River, Sydney Harbour (https://freesound.org/people/DangerLaef/sounds/692542/) | DangerLaef | CC0 1.0 |
| `world/surf.*` | waves on seawall 01 (https://freesound.org/people/Mobius_Play109/sounds/649996/) | Mobius_Play109 | CC0 1.0 |
| `world/ferry-wake.*` | back of ferry boat.wav (https://freesound.org/people/mrmayo/sounds/74916/) | mrmayo | CC0 1.0 |
| `world/dawn-birds.*` | Morning Chorus.wav (https://freesound.org/people/samarobryn/sounds/467066/) | samarobryn | CC0 1.0 |
| `world/water-splash.*` (takes 1–2) | Foley_Natural_Water_Jump_Mono.wav (https://freesound.org/people/Nox_Sound/sounds/585744/) | Nox_Sound | CC0 1.0 |
| `world/water-splash.*` (take 3) | Water Splash in Lake 05.wav (https://freesound.org/people/vero.marengere/sounds/524524/) | vero.marengere | CC0 1.0 |
| `world/water-splash.*` (takes 4–5) | Rocks Thrown in Water (https://freesound.org/people/Kraftaggregat/sounds/737644/) | Kraftaggregat | CC0 1.0 |
| `world/gulls.*` (take 1) | Seagulls in Kiel.wav (https://freesound.org/people/svenne2000/sounds/507380/) | svenne2000 | CC0 1.0 |
| `world/gulls.*` (take 2) | Seagulls_short.wav (https://freesound.org/people/Lydmakeren/sounds/510917/) | Lydmakeren | CC0 1.0 |
| `world/gulls.*` (take 3) | seagull 2 fx.wav (https://freesound.org/people/Snapper4298/sounds/166710/) | Snapper4298 | CC0 1.0 |
| `world/gulls.*` (take 4) | Seagulls.wav (https://freesound.org/people/nifvimp/sounds/680736/) | nifvimp | CC0 1.0 |
| `world/ferry-horn.*` (take 1) | Ship Horn - Fog Horn - Cruise Ship Grand Princess (https://freesound.org/people/coalcon/sounds/636075/) | coalcon | CC0 1.0 |
| `world/ferry-horn.*` (take 2) | Long Distant Foghorn.aiff (https://freesound.org/people/Danjocross/sounds/507471/) | Danjocross | CC0 1.0 |
| `world/bell-tower.*` (take 1) | Church bells (https://freesound.org/people/Sadiquecat/sounds/827399/) | Sadiquecat | CC0 1.0 |
| `world/bell-tower.*` (take 2) | Church Bell (https://freesound.org/people/LuzCuro/sounds/864202/) | LuzCuro | CC0 1.0 |
| `vehicles/jet-texture.*` | Afterburner (https://freesound.org/people/TiesWijnen/sounds/413312/) | TiesWijnen | CC0 1.0 |
| `vehicles/car-texture.*` | CarRumble1.wav (https://freesound.org/people/Gx3Gary/sounds/133831/) | Gx3Gary | CC0 1.0 |
| `ui/tactile.*` (takes 1–3) | Impact Sounds 1.0: `impactSoft_medium_001`, `impactGlass_light_002`, `impactWood_light_001` (https://kenney.nl/assets/impact-sounds) | Kenney (www.kenney.nl) | CC0 1.0 |
| `ui/tactile.*` (take 4) | Wind Chimes (Freesound pack 22415): `wind chimes - single 01.wav` (https://freesound.org/people/Anthousai/sounds/398494/) | Anthousai | CC0 1.0 |

Loops are high-passed, equal-power crossfaded into seamless cycles, DC-removed, and integrated-loudness normalised to
−24 LUFS; one-shot sprite takes are onset-aligned (2 ms pre-roll), raised-cosine faded, and normalised to −24 LUFS
(loudest 100 ms, −1.5 dBFS peak ceiling). All banks ship as dual-format Ogg Opus (`.ogg`) + AAC-LC in MP4 (`.m4a`)
and load lazily only after the first audio unlock gesture.

## The races (`race/`)

**Made by AI, not recorded.** The races' knocks, tyres, nitro, passing cars and jets, spray and music (`race/`) were made
from written descriptions on 29 Dec 2026 with the owner's Higgsfield account. They are not to be passed off as recordings
or as made by a person (terms of use, 16 Dec 2026, section 5.2). The terms lay no claim to what is made and do not
restrict its commercial use (sections 4.2 and 4.4).

| Files | Model | Description given |
|---|---|---|
| `race/crash.m4a`, `race/crash1.m4a`, `race/crash2.m4a` | Seed Audio 1.0 | one car crash into a concrete barrier: metal, glass, debris (its first blow, its second, and one laid together from its last with a knock and a scrape from below) |
| `race/bump0.m4a`, `race/bump1.m4a` | Seed Audio 1.0 | two cars bump doors, dull metal thud (two of its knocks) |
| `race/bump2.m4a`, `race/bump3.m4a`, `race/bump4.m4a`, `race/bump5.m4a` | Seed Audio 1.0 | the same knocks laid together with pieces of the car crash, the scrape and the plane wreck above and below, each toned differently |
| `race/scrape.m4a` | Seed Audio 1.0 | car scraping along steel rail, steady (a loop) |
| `race/skid.m4a` | Seed Audio 1.0 | car tyres screeching, long steady drift (a loop) |
| `race/nitro.m4a`, `race/nitro1.m4a`, `race/nitro2.m4a` | Seed Audio 1.0 | nitro boost, gas burst, flame whoosh (the third, for the strongest, with a passing car under it) |
| `race/passby.m4a`, `race/passby1.m4a` | Seed Audio 1.0 | race car zooms past, very close, fast |
| `race/jetby.m4a`, `race/jetby1.m4a` | Seed Audio 1.0 | fighter jet flyby, low and very fast |
| `race/burner.m4a`, `race/burner1.m4a`, `race/burner2.m4a`, `race/burner3.m4a`, `race/blaze.m4a` | Seed Audio 1.0 | jet afterburner ignites, thump, roar (the last, for the strongest, with the plane wreck's boom and a flyby laid under it) |
| `race/wreck.m4a`, `race/wreck1.m4a` | Seed Audio 1.0 | plane wreck, deep boom, metal tears |
| `race/spray.m4a`, `race/spray1.m4a` | Seed Audio 1.0 | fast hull slaps water, hissing spray |
| `race/music.m4a` | Sonilo Music | instrumental arcade racing music, 128 beats a minute (23 bars of it in three parts: a groove, the loud part it leads into, and a quiet one that builds up to the loud one) |

They are high-passed, trimmed, faded, given more of the middle notes a phone's speaker plays, evened out and encoded as AAC in MP4 by `flyby-sydney-lab/games/tools/sounds.mjs`.
Engines, wind, road and the notes in the races are synthesised.
