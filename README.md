# Road Rage: Hyderabad

A comedic top-down browser driving game set on Hitech City / Gachibowli roads. Ride a bike or drive a car,
spot rule-breakers (wrong-side riders, lane cutters, signal jumpers, rash speeders) and punish them:
slap, ram or challan photo. No gore, only gussa.

**Play:** https://roadrage.dasikalabs.com/

`og-image.jpg` (1200x630) is the picture shown when the link is shared; the tags pointing to it are in the `<head>` of `index.html`.

## How to play
First-time players get a short hands-on tutorial when they press Start: drive, steer, brake, slap and take a challan photo on an empty road, with nothing to lose. **Skip** (or Enter) leaves it at any point. Replay it any time with **How to play** on the title screen, or the T key.

## Controls
| Keyboard | Touch | Action |
|---|---|---|
| Arrows / WASD | Drag the left side / steer pad | Drive (touch auto-cruises and follows traffic) |
| ↓ / S | BRAKE button | Brake |
| Space | SLAP button (lights up when an offender is alongside) | Slap |
| E | PHOTO button (lights up when one is straight ahead) | Challan photo (a shot with no offender in frame costs 25) |
| H | HORN button | Horn |
| P | PAUSE button | Pause |
| M | | Mute |
| T (title) | How to play button | Start the tutorial |
| Enter (in the tutorial) | Skip button | Skip the tutorial |
| V | Speed control on the title and pause screens | Player speed: Normal, Fast, Full josh |
| S (game over) | Share button | Share your scorecard |

Ramming pays 250 but costs a dent, a slap pays 150 and a photo 75. The last 30 seconds are rush hour: more offenders, up to 3 at once.
Your best score is saved in the browser.

**Speed** is Normal by default. Fast (x1.2) and Full josh (x1.4) raise your cruise speed, top speed and acceleration (never above 112 km/h), and rash speeders speed up to match. Full josh also quickens the game itself: offenders arrive more often (every 6 s, down to 4), you have 8 s instead of 10 to punish each one, and traffic going your way is about 15% faster. Scoring is the same at every level.

**Share** on the game over screen makes a picture of your score on your own device. Phones open the share sheet; on most computers the picture is downloaded and the text copied.

Avoid innocents, don't jump reds, keep left, and keep your BP down.

## Play on your phone / install
The game works in landscape and portrait on phones and can be installed as an app (fullscreen, works offline after the first load).

**Android (Chrome):** open the link above, tap **Install app** on the title screen (or Chrome menu → *Install app* / *Add to Home screen*). Launch it from the home screen.

**iPhone / iPad (Safari):** open the link above, tap the **Share** button, then **Add to Home Screen**. Launch it from the home screen icon.

Tips: turn the phone sideways or hold it upright, both layouts are supported. Drag on the left to steer, tap SLAP / PHOTO on the right.
If you push an update, players get it the next time they open the app while online (the page is fetched network-first). Bump `VERSION` in `sw.js` when you change the icons or manifest.

## Run locally
The game is a single self-contained `index.html` with no dependencies; open it in any desktop browser (works from `file://`).
The install and offline features (`manifest.webmanifest`, `sw.js`, `icons/`) need https or `http://localhost`, e.g. `npx http-server .` or `python3 -m http.server`.

## Design
See [docs-spec.md](docs-spec.md) for the prototype spec.

## Fonts

The game embeds a subset of **Baloo 2** and draws the Telugu city name as an outline from **Baloo Tammudu 2** (Google Fonts, by Ek Type), both used under the SIL Open Font License 1.1 (https://openfontlicense.org). Only the Baloo 2 characters the game uses are included, as base64 WOFF2 inside `index.html`.
