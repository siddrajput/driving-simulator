# Coastal Highway — Test Drive Simulator

**Version v1.0.5** — a complete, playable 3D open-road driving simulator in a single self-contained HTML file. No build step, no external assets at all — Three.js 0.160.0 is bundled inline.

## How to run

Open `index.html` directly in a modern browser (including as a downloaded file on a phone — no server or internet needed), or serve it locally:

```bash
cd driving-simulator
python3 -m http.server 8000
# then open http://localhost:8000/
```

No internet needed: Three.js 0.160.0 is inlined in the file, so it works offline and as a `file://` download. Everything else — world, cars, audio — is generated in code. Best time is saved in `localStorage`.

## The game

A “Test Drive” inspired coastal highway: a winding two-lane road several kilometres long (about 7.5 km, multiple minutes of driving) built from a Catmull-Rom spline. Cliffs rise on the left, the animated ocean is on the right, with distant snow-capped mountains, instanced trees and rocks, guardrails, mile markers every 500 m, curve/speed signs, overlook pull-offs, and **2 tunnels** (lighting dims inside and your headlights switch on automatically).

## Modes

- **Time Trial** — 10 checkpoint gates, roughly 650–680 m apart. Start with 60 seconds; each gate adds **+25 s**. Finish all 10 for a results screen with total time and best time (saved in `localStorage`). Run out of time and the run ends. The numbers are beatable: averaging 80 mph covers 700 m in about 20 s against a 25 s allowance.
- **Free Cruise** — no timer. Drive the full highway, enjoy the coast, dodge traffic. Police still patrol.

**Police pursuit (both modes):** speeding more than ~30 mph over the 65 mph limit, hitting traffic, or reckless driving raises your wanted level (1–3 stars). Police cars spawn, chase with flashing lights and a two-tone siren, and try to ram/block you. Their top speed is slightly below your car's top speed, so you can outrun them. Escape by staying **over 400 m away for 8 seconds** — wanted clears. If you are under 5 mph with a police car within 12 m for 4 seconds, you are **BUSTED**.

## Cars

| Car | Top speed | Acceleration | Grip | Notes |
| --- | --- | --- | --- | --- |
| **Apex GT Coupe** | 165 mph | ★★★★ | ★★★★ | Balanced all-rounder |
| **Vortex R Supercar** | 205 mph | ★★★★★ | ★★★ | Fastest, least forgiving |
| **Falcon S Sedan** | 150 mph | ★★★ | ★★★★★ | Best grip/handling, slower accel |

Pick a car on the start screen; its stats are shown there.

## Controls

| Key | Action |
| --- | --- |
| W / ↑ | Throttle |
| S / ↓ | Brake / reverse |
| A D / ← → | Steer |
| Space | Handbrake (drift — reduced rear grip, yaw boost) |
| Shift | Nitro boost (limited, recharges slowly) |
| R | Reset to road (damage 0, −5 s in Time Trial) |
| C | Camera: chase / far chase / hood / top-down |
| P / Esc | Pause (Resume / Restart / Quit to menu) |
| M | Mute |
| H | Help overlay |

Touch devices get on-screen steer / throttle / brake / nitro buttons. Gamepad is supported: left stick steers, RT throttle, LT brake, A nitro.

## Features

- **Physics (sim-cade, fixed 1/120 s timestep):** engine force curve with torque falling off as speed rises, braking, drag + rolling resistance, per-car top speed, speed-sensitive steering lock, grip-limited yaw (understeer at high speed), visible nose dive under braking, squat under acceleration, body roll in corners, handbrake drift, nitro, off-road/shoulder grip loss and heavy slowdown.
- **Traffic:** oncoming and same-direction sedans, trucks and vans in distinct box-built shapes/colours, lane offsets ±1.9 m, 45–75 mph, brake lights when you close in behind them, slow trucks, despawn/respawn so they never appear within 80 m of you.
- **Damage:** collisions with traffic, police and guardrails cost speed and add damage (0–100). Over 70: smoke and sparks. At 100: CRASHED screen — press R / Repair to respawn. The car is clamped to the road corridor; off-road is a heavy slowdown and rumble, never a void.
- **HUD:** big mph speedometer, tach bar, gear (derived from speed), timer, checkpoint counter, wanted stars, damage and nitro bars, position messages, and a north-up 2D minimap (canvas) drawing the road spline, player arrow, traffic dots, police dots and the next checkpoint.
- **Audio:** 100% synthesized WebAudio — engine oscillator pitched to RPM/speed, skid noise, collision thud, two-tone siren, checkpoint chime, nitro whoosh. Starts on your first click (Start button); M mutes.
- **Presentation:** sky gradient, sun + fog + shadows (directional light), start screen, pause menu, results / busted / crashed screens.

## Files

- `index.html` — the whole game (v1.0.5)
- `README.md` — this file

## v1.0.1 fix (Nov 26, 2026)

- **START ENGINE did nothing when opened as a downloaded file:** v1.0.0 loaded Three.js from the unpkg CDN via an ES-module import map, so with no network (or a viewer that blocks module/CDN loads) the whole module script never ran, the click listener was never attached, and the button failed silently. v1.0.1 inlines Three.js 0.160.0 in the file — no CDN, no network, works as a `file://` download on desktop and phone.
- The button can no longer fail silently: load/start errors are shown on the start screen, `startGame()` is wrapped so a failure shows a readable message, audio init can never block starting, and a watchdog reports if the game code never boots (e.g. WebGL unavailable). Enter also starts the game.
- **Phone:** touch controls now use pointer events (+ touch fallback), and when touch controls are active the HUD (speedo, damage/nitro bars) moves clear of the on-screen buttons so nothing overlaps them.

## v1.0.2 fix (Nov 26, 2026)

- **Phone HUD overlaps found in a real-browser audit of v1.0.1, fixed:** the N₂O touch button covered the speedometer, and the Sound button covered the CHECKPOINT label on narrow phones. On touch devices the speedometer now sits top-right under the minimap, damage/nitro bars top-left, and the Sound button moves to the lower-left on narrow screens. On landscape phones the HUD compacts (smaller minimap/speedo, bars centred under the timer, N₂O moved to the left cluster) and START ENGINE is pinned to the bottom of the screen so it is always reachable without scrolling.
- Added an inline favicon (silences the `/favicon.ico` 404 when served over HTTP).

## v1.0.3 fix (Nov 26, 2026)

- **Audio error while reversing:** `player.gear` is the string `'R'` in reverse, and `updateAudio()` fed it into oscillator-frequency math, producing `NaN` and a `setTargetAtTime` exception every frame while reversing. The audio update now uses a numeric gear (1 when reversing). Found by the phone audit's console log.

## v1.0.4 fix (Nov 26, 2026)

- **Left/right steering was reversed:** pressing Right (D / → / right touch button) turned the car screen-left, and Left turned it screen-right. Root cause: the chase camera sits behind the car looking along +Z, so screen-right is world −X, but Right input increased heading, which moves the car toward world +X (screen-left). Fixed at the steering input — Right/D/→ now decreases heading, Left increases it, and the gamepad stick sign is flipped the same way. Front-wheel angle, body roll and drift all follow from the same input, so they flip with it. Verified in a real browser: holding Right moves the car screen-right, holding Left moves it screen-left, for keyboard and touch.

## v1.0.5 fix (Nov 26, 2026)

- **PC: car wouldn't drive and camera wouldn't change.** Root cause, reproduced in a real browser: on a direct page (file:// or HTTP) W and C work fine, but when the game is embedded in an app panel/iframe and the outer app has focus, keyboard events never reach the game — holding W left speed at 0 and C left the camera on 0, exactly as reported. The game had no keyboard-independent controls on PC (drive buttons only appeared on touch devices).
- **Fix:** on-screen drive buttons (gas, brake, steer left/right, nitro) are now always shown, on desktop too, so the car is fully drivable with the mouse alone; a visible 📷 camera button on the HUD cycles Chase / Far Chase / Hood / Top-Down and shows the current camera name (same action as C). Clicking the road gives the canvas keyboard focus, START now focuses the canvas (and drops focus from the button), arrow keys no longer scroll the outer page while driving, and losing window focus clears all inputs instead of leaving the car stuck at full throttle. HUD re-flows on desktop so the buttons stay clear of the speedo, bars and minimap. Verified in a real browser: keyboard, mouse-held gas, camera button, and touch — see the v1.0.5 numbers in the fix report.
