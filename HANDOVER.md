# Speed Beeper: handover for Claude Code

Written 2026-12-08 from the chat session where the first two versions were built.
Owner: Eric (GitHub account `idlav67`). This is a personal project, separate from the
Black Bike Wheels / Canyon sites. Do not put it in any of the shop repositories.

## 1. What this is and why

One of Eric's vehicles has no cruise control. He wants to hold his speed by ear instead
of watching the speedometer: the phone ticks, and the ticking changes with how far he is
above or below the speed limit, like a parking sensor for speed.

His requirements, in his words where possible:

- Runs on his iPhone. It does not need raw satellite data, "I just need to know the speed."
- "The signal frequency goes up and down depending on my speed when I'm exceeding the
  speed limit or going below the speed limit. So I can kind of control it by sound."
- It should know the speed limit where he is.
- "It should build up to a max of 10 miles an hour over", then "max out the sound or
  maybe just make it one continuous sound."
- "I need an option to change that max ... either 10 miles over or 5 miles over or
  20 miles over. So I can adjust that myself."
- He wants to do as much as possible from his phone.

## 2. Current state (v6; the table below was written at v2)

| Item | State |
|---|---|
| Web app (`index.html`, single file, no dependencies, no build step) | Built, v2 |
| Home-screen icon (`icon.png`, 180x180) | Built |
| Tested in headless Chromium with fake GPS and mocked map data | Passed, no console errors |
| Tested on a real iPhone | **Not done** |
| Sound actually listened to by anyone | **Not done** |
| Live OpenStreetMap lookup on a real road | **Not done** (only mocked) |
| GitHub repository | **Does not exist yet** |
| Hosting (GitHub Pages) | **Not set up** |
| Native iOS app | **Not started**, Eric is considering it (section 7) |

The chat session could push to existing repositories but could not create a new one,
which is why nothing is on GitHub yet.

## 3. Files

- `index.html`: the whole app. Markup, CSS and script in one file, ES5-style JavaScript
  in a single IIFE. The version label is the `#ver` element (currently `v6`); bump it on
  every change so Eric can see which build is on his phone.
- `icon.png`: referenced as `apple-touch-icon` and favicon. Must sit next to `index.html`.
- `HANDOVER.md`: this file.

Settings persist in `localStorage` under the key `speedBeeper`
(`target, auto, style, vol, speak, maxOver`), wrapped in try/catch.

A test hook is exposed as `window.__speedBeeper = { S, plan, parseMax, pickWay }`.

## 4. How it behaves

### Screen
- Big speed readout in mph. Background tint: green on target, red over, blue under.
- Target row: −5, −1, +1, +5. Any nudge switches off "Follow speed limit".
- "Follow speed limit" toggle (on by default) and "Hold this speed" (sets the target to
  the current speed and switches to manual).
- Sound style: "Always ticking" (default) or "Only when off".
- "Solid tone at": +5 / +10 / +20 (default +10).
- Volume slider, "Voice" toggle (speaks limit changes), "Try without driving" (practice
  mode with a fake speed slider, no GPS needed).
- Start / Stop. Audio, speech and GPS all start from the Start tap, because iOS needs a
  user gesture.

### Constants (top of the script)
- `MIN_MOVING = 5` mph. Below this it is silent, so it does not tick at red lights.
- `BAND = 1` mph either side of target counts as on target.
- `STALE_MS = 6000`. A GPS fix older than this means no speed and no sound.

### Sound mapping (`plan()`)
`d = speed − target`, `M = maxOver`, `k = clamp((d − BAND) / (M − BAND), 0, 1)`.

"Always ticking":
- On target (|d| ≤ 1): soft tick, 660 Hz, 35 ms, gain 0.35, every 0.6 s.
- Over (1 < d < M): 660 × 2^k Hz, interval 0.6 × 0.18^k s. At M = 10 that runs from
  about 2 ticks a second to about 8 a second.
- At or past the max (d ≥ M): one solid tone, 1320 Hz.
- Under (d < −1): 660 × 2^(d/14) Hz (floor 300), interval 0.6 × 2^(−d/5) s (cap 1.5 s).

"Only when off":
- On target: silent.
- Over: 988 Hz, interval 1.0 × 0.11^k s, solid 988 Hz tone at the max.
- Under: 330 Hz, interval from 1.0 s down to 0.12 s as it gets further under.

Ticks are Web Audio triangle oscillators scheduled about 120 ms ahead by a 50 ms
`setInterval` (`pump()`). When the tempo speeds up, the next tick is pulled in at once
so the sound does not lag. The solid tone is one persistent oscillator whose gain is
ramped up and down (`solid()`).

### Speed (`onPos`)
`navigator.geolocation.watchPosition` with `enableHighAccuracy`. Uses `coords.speed`
when present, otherwise distance over time between fixes. Light smoothing: 35% old,
65% new.

### Speed limit (`maybeLookup`, `lookup`, `pickWay`, `gotLimit`)
- Source: OpenStreetMap through the Overpass API. Query:
  `way(around:35,lat,lon)[highway][maxspeed]; out tags geom;`
- Endpoints, tried in order: `overpass-api.de`, then `overpass.private.coffee`.
- Asks again after moving 120 m or after 30 s, never more often than every 8 s.
- `pickWay` takes the nearest road within 35 m and adds a penalty of up to 40 m for a
  road running across the direction of travel, so a cross street is not picked.
- `parseMax`: "45 mph" → 45, a bare number is km/h and is converted, "none" and
  "signals" → unknown.
- When the limit changes it says "Limit 45". When the map has no limit it keeps the
  last target and says so, on screen and by voice.

### iPhone-specific handling already in the code
- `navigator.audioSession.type = 'playback'` so it sounds with the ringer switch off.
- Screen wake lock, re-requested when the page becomes visible again.
- `apple-mobile-web-app-capable` and friends, so it opens full screen from the home screen.

### v3 changes (2026-12-08, Claude Code session)
Eric opened v2 on his iPhone while parked: GPS was good (7 ft) but no limit appeared.
- Standing still (under `MIN_MOVING`) the lookup now searches `NEAR_STOPPED_M = 100` m
  instead of 35 m, and repeats every 30 s (8 s after a failed request) until a limit is
  found. Driving is unchanged: 35 m (`NEAR_M`).
- The retry also runs from the 50 ms timer, not only from GPS callbacks.
- The note under the target now says which case it is, even with no target set:
  "Looking up the speed limit...", "No road with a limit within N ft on the map.",
  "Could not reach the map. Will try again."
- Found while testing on 2026-12-08: `overpass-api.de` was answering 502 "at capacity"
  and 429 on most requests, and `overpass.private.coffee` (also `overpass.kumi.systems`)
  returned HTTP 200 with an HTML error page ("open64: No such file or directory").
  No other public mirror answered from a browser. The app treats both as "could not
  reach the map" and retries, but the free map source is unreliable. This makes item 4
  below (TomTom / HERE, both need an API key) worth evaluating.

### v4 changes (2026-12-08, same session)
On Eric's iPhone v3 showed "Could not reach the map": both Overpass servers were down.
- Third lookup source, used only when both Overpass servers fail: the OpenStreetMap data
  server, `https://api.openstreetmap.org/api/0.6/map.json?bbox=...` (`osmApi()`). It
  returns everything in a box, so the app filters to roads with `highway` and `maxspeed`,
  rebuilds their geometry from the nodes, and keeps the answer (`cache`, 10 minutes).
  `fromCache()` answers later lookups with no network until the car leaves the box.
  The box is 150 m either side when parked, growing to 500 m at speed.
- That server is meant for map editing, not app traffic. One driver using it as a
  fallback is light, but do not make it the first choice or ship it to many users.
- A failed Overpass server is skipped for 5 minutes (`badUntil`) so each lookup does not
  wait on it again.
- Layout: the big speed number ran over the GPS status line in Safari, where the page is
  shorter. `#readout` is now a size container and `#speed` sizes from its height (`cqh`).
- The idle status line reads "Tap Start. Allow location if your phone asks." iOS only
  asks the first time.
- Tested 2026-12-08 against the real servers with fake GPS at Times Square: Overpass
  502, backup broken, data server answered, app showed "Limit 25 on 7th Avenue" in about
  1.4 s; a later lookup inside the box used no network.

### v5 changes (2026-12-08, same session)
Eric heard no sound at all on his iPhone (v3, home-screen app, practice mode, on target).
Cause not confirmed; these are defensive changes, untested on iOS:
- Speech is unlocked before the audio engine is created, not after. Starting speech
  after the `AudioContext` is a known way to leave it paused on iOS.
- `wakeAudio()` resumes the context whenever it is not `running`: from `pump()`, after
  each spoken line, on returning to the app, and on any touch.
- `keepAlive()`: where `navigator.audioSession` is missing (older iOS), a looping silent
  `<audio>` element is played so the ringer switch does not mute Web Audio.
- Two clear beeps on Start (660 then 990 Hz). No beeps means the phone is blocking sound.
- Status line shows "Sound is paused by the phone. Tap anywhere to wake it." when the
  context is not running, and "Volume slider is at zero." when it is.

### v6 changes (2026-12-08, same session)
v5 confirmed on Eric's iPhone: sound works, and keeps playing with the app minimized.
But minimized, the ticking slowed down: iOS runs a background page's timer about once
a second and `pump()` only queued 120 ms of ticks.
- `pump()` queues 2.2 s ahead when `document.hidden`, 120 ms otherwise. Off screen the
  sound therefore reacts to a speed change up to about 2 s late.
- Tested on desktop with the timer forced to 1 s and `document.hidden` forced true:
  3.6 ticks a second against 3.57 expected.
- Not known: whether iOS keeps delivering GPS fixes to a minimized web app. If it does
  not, the speed goes stale after `STALE_MS` and the app goes silent. Ask Eric after a
  drive. This is the main case for the native app (section 7).

## 5. Known limits and open questions

1. Nothing has been checked on a real iPhone. First things to confirm: sound with the
   ringer switch off, speech alongside the ticks, wake lock from the home screen,
   location permission prompt.
2. As a web page it only works while it is open on screen. If the phone locks or he
   switches apps, the sound stops. This is the main reason a native app is on the table.
3. GPS speed lags by a second or two.
4. OpenStreetMap limits are good on highways and main roads and patchy on small rural
   and neighborhood roads. Google's speed limit data was looked at and ruled out on cost.
   TomTom and HERE were mentioned as possible alternatives; neither has been evaluated.
5. The public Overpass servers are shared and rate limited. Fine for one driver, but
   check how it behaves with weak signal.
6. Holding the last limit when the map has none can be wrong, for example coming off a
   highway onto an unmapped street. It is announced, but worth a rethink after a road test.
7. The sound mapping numbers are first guesses. Expect Eric to tune them after driving.

## 6. Next step: get the web version on his phone

1. Create a new **public** repository `idlav67/speed-beeper`.
2. Add `index.html`, `icon.png` and this file at the root, on `main`.
3. Turn on GitHub Pages: deploy from branch `main`, folder `/`.
4. Confirm `https://idlav67.github.io/speed-beeper/` loads over HTTPS. Geolocation
   needs a secure address.
5. Tell Eric to open it in Safari on the iPhone, then Share → Add to Home Screen.
6. Road test, with someone else driving or the phone mounted, then tune.

## 7. If he goes native (iOS)

Eric is weighing a native app, possibly for the App Store. Nothing is decided. Verify
the Apple specifics below against current Apple documentation before relying on them.

- Needs a Mac with Xcode. Xcode comes from the Mac App Store under his Apple ID, so he
  installs it himself.
- Free Apple ID: installs to his own phone, but the app reportedly stops after 7 days.
  Paid developer account, reportedly $99 a year: about a year on his own phone, or the
  App Store.
- No Apple review for his own registered devices. Review applies to the App Store and
  to outside TestFlight testers.
- Steps that need him: signing in to his Apple account in Xcode, plugging in the phone,
  the App Store forms.

What native would fix: sound and GPS with the screen locked or another app in front
(background location and audio), and steadier speed readings from CoreLocation.

Suggested shape, to confirm with Eric before building: SwiftUI, CoreLocation for speed
and heading, AVAudioEngine for the ticks and tone, AVSpeechSynthesizer for the voice,
the same Overpass lookup. Port the numbers in section 4 as they stand so the web and
native versions sound alike, then tune in one place.

## 8. Working with Eric

- He works mostly by voice and often from his phone. Keep replies short and plain.
- Show him the change and wait for his go-ahead before anything goes live, the same
  way the shop site is handled.
- Verify fixes yourself before handing them over. He should not have to be the tester
  for things that can be checked in a browser.

## 9. How v2 was tested

Playwright with headless Chromium, 390x844 viewport:
- Practice mode at fake speeds 0 to 70 with the max at 5, 10 and 20: tick rate, pitch,
  the switch to the solid tone, and the tone shutting off on Stop and on dropping back.
- A fake GPS drive at about 54 mph with mocked Overpass data: speed readout, limit
  picked up (55), target following it, and the "no limit on the map" fallback.
- `parseMax` and `pickWay` unit checks, including picking the cross street only when
  travelling along it.
