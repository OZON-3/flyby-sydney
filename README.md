# Flyby Sydney

Fly a small jet over a pixel-art Sydney built from open map data and discover events as beacons of light
at their venues. Land anywhere to walk the streets, or bring your car to drive them.

Play it: https://ozon-3.github.io/flyby-sydney/

This repository holds only the built game. The events are invented samples at real venues.

**Test build.** The game now draws the city with its new renderer. Some things are not finished yet; the game lists
them the first time it opens. To play on the usual renderer, add `?renderer=cpu` to the address.

**New in this build (2 Jan 2027):** Street Race (four Sydney courses: Harbour Road, City Streets, Bondi Run, Broadway)
and Jet Race (two courses: Harbour Run, Ocean Cliffs), fitted to the new look with motion blur, dedicated race audio,
and 247 pre-recorded shader programs (plus the event cards and off-map Greater Sydney discovery updates from 1 Jan).

**Earlier (1 Jan 2027):** a faster first start when nobody has opened the page for a while, and the start page
works where web fonts are blocked or slow. The game itself looks and plays as before.

**Earlier (31 Dec 2026):** the new look. The whole city is lit, shaded and coloured anew, with real shade
that moves with the hour, wet streets that mirror the lights, and shop fronts, doors and signs on the houses. Evenings
follow the real season, and the night is brighter. Traffic keeps its lanes and stops at the lights, people walk in groups,
and landing, getting out, the called car and the called jet have their own camera. The car swims, leaves a wake and shows
the way out of the water. Houses on slopes stand on the ground, narrow streets have no parked cars, and lamps, trunks and
benches are solid. New recorded steps; the sound starts with the first touch.

**Earlier (28 Dec 2026):** Fixed Sydney Radar teal sweep stutter/breakage after opening an event card and
clicking Back to Radar (removed `display: none` teardown of live composited sweep animations, added clean portrait
occlusion suspend/resume, preserved fresh post-idle discovery sweep timing, and instant target reticle repaint).

**Earlier (27 Dec 2026):** Background flight now pauses cleanly while the Sydney Radar Launch Portal
is open so the jet never drifts away before takeoff, and clicking Fly Sydney (or closing the portal) spawns at a
deterministic starting point over My Location, the active suburb filter, or your searched suburb (with header label
sync); natural-language vibe & Sydney suburb search (e.g. "chill in bondi", "food in bondi", "romantic date in surry
hills", "free things to do near circular quay", plus inline time hints like "tonight" and "weekend") with 45 Greater
Sydney geo-radius anchors and automatic Radar Scope re-centring; multi-page feed pagination across both Sydney Radar
and Live Feed; streamlined 2-indicator launch loading (Kangaroo fill + Fly Sydney progress) with Harbour Air-Traffic
Clearance status badge.

**Earlier (26 Dec 2026):** Live-only anonymous interaction telemetry wired to an isolated Sydney/Oceania
backend (automatically disabled on local dev, QA/debug params, bots, and opted-out devices) with updated Privacy Policy
and a Settings opt-out toggle ("Usage data -> Share anonymous usage").

**Earlier (25 Dec 2026):** On iPhones the game no longer fills the browser's memory until Safari closes the
page in the middle of play. Streets also come in a little sooner after a landing. Nothing else has changed.

**Earlier (24 Dec 2026):** Hybrid real-recording (CC0 1.0) + upgraded WebAudio DSP sound overhaul: stereo
architectural Convolver reverb (tunnels, bridge decks, CBD canyons, harbour walls) with warm bus mastering; deeper
sub-bass jet afterburner with crisp turbo popping and real CC0 afterburner texture; aggressive cross-plane V8 muscle
car engine and exhaust rumble; intensity-crossfaded stereo rain, wind gusts, and speed-of-sound lightning-synced
thunder with tunnel/shelter muffling; Sydney harbour lap, coastal surf, Australian dawn birds, gulls, ferry horns,
bell towers, and spatial water splashes; luminous launch swell and subtle tactile HUD/re-opened Radar cues while
keeping the initial Launch Radar Portal 100% silent.

**Earlier (23 Dec 2026):** Harbour UI & flight HUD redesign featuring illustrated Sydney Harbour launch
artwork, Koala radio operator and Kangaroo pilot (with instant Radar launch and bottom-up Kangaroo 3D loading gauge),
golden-ratio continuous radar sweep with bearing-synchronised event pings, illustrated event postcards, and responsive
phone and tablet layouts; sustained 60 fps jet landscape upgrades (realistic earth/rocky banks, weathered asphalt &
lane markings, varied tree species crowns, detailed rooftops, softer volumetric clouds with overhead seam fix, and
seamless stitched building roofs across chunk boundaries).

**Earlier (14 Dec 2026):** fuller soft volumetric clouds with carved flight tunnels and wingtip spirals;
city-wide solid hillside roads, flush walking/driving ground sync, visible street fences/walls/hedges/bollards, and
longer daytime building window visibility; walking Sydney pedestrians, amphibious Coralback boating and harbour jet skis
with fluid wakes, Sydney glass bus shelters, restored Georgian Parliament House on Macquarie St, the Harbour Bridge
Climb walkway to the 135 m summit, simulated Sydney trains and Parramatta River ferries, leafy broadleaf tree canopies,
new street props, vehicles, yachts and ferries, comfort controls, low-sun shadows, lamp-halo depth fading, and optional
All of Sydney 61 × 62 km Metro preview (`?metro=1`) plus full Classic renderer polish (`?renderer=cpu`).

**Tell us how it felt.** Open the ? menu (or the known-issues panel) and tap "Copy report": it copies a short note
about your session for you to paste into a message. On the live site, the game also sends anonymous, aggregated
interaction counts (no personal data, IP addresses, or cookies) which can be turned off at any time in Settings.

Map data © OpenStreetMap contributors (ODbL), through OpenFreeMap vector tiles (OpenMapTiles schema) and
the Overpass API; buildings also from Overture Maps Foundation and Microsoft's Global ML Building Footprints (ODbL);
elevation from the AWS Terrain Tiles (Mapzen terrarium). Credits are shown in the game.
