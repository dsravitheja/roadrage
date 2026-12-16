# Road Rage: Prototype Spec (v0.1)

## 1. Vision
A comedic, slightly realistic top-down driving game set on Hyderabad roads. The player rides
a bike or drives a car through Hitech City / Gachibowli traffic and punishes drivers who break rules.
There is no gore and nobody dies: offenders get slapped, bumped into slapstick mishaps, or fined.

**Prototype goal:** answer one question: *is chasing and punishing violators fun?*

## 2. Scope (prototype only)
| In | Out (later) |
|---|---|
| 1 level inspired by Hitech City / Gachibowli | Other areas (Old City, Tank Bund, ORR) |
| Bike + car | Auto, scooter, unlockables |
| 4 violator types | More violator types |
| 3 punishments: slap, ram, challan photo | Honk-shame |
| Score, BP meter, 3-minute run | Progression, leaderboard, saves |
| Keyboard controls, desktop browser | Touch/mobile controls |
| Simple shapes + a few drawn sprites, synth sounds | Art pass, voice acting, music |

## 3. Platform and tech
- Single `index.html` with HTML5 Canvas and plain JavaScript, no build step and no dependencies.
- Runs in any desktop browser at 60 fps. Resolution 960×600, scaled to fit the window.
- All art is drawn in code (rectangles and simple shapes), so there are no asset files to manage.

## 4. Camera and world
- Top-down view. The road scrolls vertically and the player drives "up" the screen.
- **Road:** 6 lanes, 3 in each direction with a central divider. The player's side is the right half
  (traffic in India drives on the left, so oncoming traffic runs down the left half).
- **Scenery strips on both sides:** glass IT office blocks, a metro pillar line, a Biryani shop,
  a chai stall, and fruit carts. Fruit carts are the comedic obstacles for ram punishments.
- **Periodic features:** a signal junction with traffic lights (red/green cycle), a flyover-ramp
  section, and a speed breaker.

## 5. Player vehicles
| | Bike | Car |
|---|---|---|
| Top speed | High | Medium |
| Steering | Very nimble, can squeeze between lanes | Wider turning, needs a full lane |
| Health (dents) | 3 hits | 6 hits |
| Best at | Slapping (gets alongside easily) | Ramming (heavier push) |

Controls: **Arrow keys / WASD** to steer, accelerate and brake. **Space** = slap. **E** = snap
photo. **H** = horn (just for fun). **P** = pause. Ramming happens by driving into the offender.

## 6. Traffic AI
- **Law-abiding traffic:** cars, autos, RTC buses and bikes that keep to their lanes, stop at red,
  and drive at steady speeds.
- **Violators (spawned at intervals and getting more frequent over time):**
  1. **Wrong-side rider:** a bike coming toward you in your lanes.
  2. **Lane cutter:** swerves across lanes without indicating, sometimes cutting right in front of you.
  3. **Signal jumper:** speeds through a red light at the junction.
  4. **Rash speeder:** weaves at high speed and sometimes clips another vehicle.
- A vehicle becomes an **offender** at the moment of violation. It **glows red** and gets a countdown
  ring (8 seconds) during which it can be punished. An arrow at the screen edge points to off-screen offenders.

## 7. Punishments
| Action | How | Points | Effect on offender |
|---|---|---|---|
| **Slap** | Get alongside (adjacent, roughly level) and press Space | +150 | Cartoon "THWACK!" text, driver wobbles, the vehicle slows and pulls over |
| **Ram** | Collide with the offender | +100, +100 bonus if they skid into a fruit cart / divider | The vehicle spins and skids; fruit flies everywhere |
| **Challan photo** | Keep the offender within camera range (in front, within ~200 px) and press E | +75 | "CHALLAN ₹1000" stamp, flash; the offender keeps driving, embarrassed |

- An offender can be punished only once. Combos (different punishments in a row inside 10 s)
  multiply the score ×1.5, ×2, and so on.
- **Ramming costs you one point of health.** Slaps and photos are free but riskier to set up.

## 8. Penalties (so the player doesn't become the rash driver)
- Hitting an **innocent** vehicle: −100 points, −1 health, and BP goes up.
- Jumping a red light yourself: −150, with "CHALLAN" issued to *you*.
- Driving on the wrong side for more than 2 s: −50 per second.
- Slapping or ramming a non-offender: −200, and the victim's "Arre!" pops up.

## 9. BP meter and run structure
- A run lasts **3 minutes**. You start with full health.
- The **BP meter** rises when offenders escape unpunished and when you take hits. Successful
  punishments lower it.
- **The run ends** when time runs out, when health reaches 0, or when BP maxes out ("You need chai.").
- End screen: score, offenders punished vs escaped, best combo, and a Hyderabadi verdict line
  (for example, "Full Josh!" or "Thoda shant ho ja, bhai").

## 10. Look and feel
- Comedic but grounded: realistic proportions and colours, with exaggerated reactions (comic text
  bursts, spinning vehicles, flying fruit).
- Pop-up text lines in Hyderabadi Hindi/English: "Kya re!", "Dimaag kharab hai kya?",
  "Nakko bhai!", "Hau, sorry anna".
- Sound: synthesized horn, thwack, crash and camera-shutter sounds using the Web Audio API.

## 11. Screens
1. **Title:** the "ROAD RAGE: Hyderabad" logo, a vehicle picker (Bike/Car), and a controls cheat sheet.
2. **Game:** HUD with score, timer, health, BP meter, and combo.
3. **Game over:** stats and a "Ride again" button.

## 12. Success check for the prototype
After 3–4 runs, ask yourself:
- Is it clear who the offender is and why?
- Is catching them a satisfying challenge, neither too easy nor too hard?
- Does the slap feel better than the ram, or the other way round? Which punishment do you actually use?
- Do the penalties stop you from driving like a maniac?

## 13. Open decisions (defaults chosen, change if you like)
- Desktop keyboard only for now; touch controls come later.
- Language of pop-ups: a mix of Hinglish and Dakhni (Hyderabadi slang).
- Run length 3 minutes, with violators getting more frequent over time.
- Endless scrolling road (not a fixed A→B route) for the prototype.
