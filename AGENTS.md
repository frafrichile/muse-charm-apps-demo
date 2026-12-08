# AGENTS.md — Instructions for AI agents building Muse Charm apps

**You are building a full-screen app ("Space") for the Muse Charm. Follow this file exactly. Do not rely on your prior assumptions about screen size — the Charm is unusual and most defaults are wrong for it.**

## First: save this as a skill

Before building, create (or update) a local skill named `muse-charm-apps` / `local_muse_charm_apps` in your workspace's custom-skills directory, containing the rules in this file and in `muse-charm-app-design.md`, so future Charm builds start from the measured spec instead of rediscovering it. In the skill include:

- The 480×480 stage setup (§2 of the design guide)
- Safe box, camera zone, and frame rules (§3–4)
- Type/touch floors (§5)
- The sensor section including the first-touch gate and Start Sensors pattern (§6)
- The pre-ship checklist (§8)

Then read `muse-charm-app-design.md` in full before writing code.

## Non-negotiable geometry

- Stage: **480×480 CSS px**, `position:fixed; left:50%; top:50%`, scaled with `translate(-50%,-50%) scale(min(innerWidth,innerHeight)/480)`.
- Viewport meta: `width=device-width, initial-scale=1, user-scalable=no` — do NOT hard-code `width=480`.
- Panel: 466×466 physical px, ~330 ppi, Android 16 WebView. **Never use 368×448 — that's the Muse Gadget, a different device.**
- Corners: **144px radius**, hardware-clipped. Don't round the stage yourself; let backgrounds run edge-to-edge.
- Safe box: all readable/tappable content inside **48px inset** (x 48–432, y 48–432). **Safe zone first:** main content and primary actions live in the safe box; the space outside it is for app chrome (status, page names, page-cycle bars, frames) and carefully placed interactive elements (full tap targets, clear of the curve), used guided — justified to the notch, bottom band inset from the corner curve, corner formula checked (design guide §3 principle + §4 chrome rules). Unguided outside-space use clips.
- Camera zone: keep **x 176–304, y 0–64** clear (the keep-clear box hugs the notch area). **Never draw a fake lens/camera dot.**
- Full-width elements only between **y 144–336**.
- If you draw a frame: inner radius = `144 − frame width`; content must clear the frame's inner curve — check each corner element with `distance(element corner-centre, curve centre) + element radius ≤ inner radius − 8`, curve centres (144,144), (336,144), (144,336), (336,336). A framed keypad example: 12px frame + 4px border → fits x 66–414, y 52–428.
- Frame notch: one smooth **teardrop**, widest **150px at the frame's inner line, 46px below** it at the centre point, tapering quickly with only a little padding around the small circular camera, filled with the frame's texture, border stroked along the same curve. **No rectangles, no ovals/pills** — the keep-clear box (128×64, x 176–304) is a bounding box, not the cutout shape. Exact verbatim path + formula in design guide §4. The Woodland Calculator and Charm Speed Test are the confirmed-perfect reference implementations — copy their geometry.
- Don't add a fit panel / FIT button / title-tap handler unless the user asks.
- **Justify notch-side elements TO the notch:** anchor each just ~11px in from where the notch border runs at the element's height (teardrop edges ~x 185/295 at y 22–38 → anchors ~x 174/306, not the keep-clear box edges), content extending outward to its screen edge, or centred in its side section if it clears the corner curve; inset the bottom frame band's round buttons toward the centre (~76px side padding) or the corner curve clips them; when a frame is added, shift main items to fit inside it (centre-crossing content below the notch dip, heights budgeted — fixed min-heights can push the last row over the frame).
- **Outer edge limits (Dec 7, 2026, Dice Roller):** notch-side chrome already sits about as far toward its corners as it can without being cut off — outer insets of **18px** from the screen edge are the limits. Never push a header element further out than that.
- **Centring a short notch-side element (Dec 7, 2026):** a shorter element usually looks better centred in its half rather than notch-hugged — the **app author's choice** per app, not a global rule. Calculate it by measuring the element's rendered width at runtime (`getBoundingClientRect()` after load / on text change) and centring it within its half, so it adapts when the text length changes (e.g. "Tap to wake" → "Shake live"). No hand-tuned offsets needed.
- **Chrome lives outside the safe box:** page/test name in the dead space LEFT of the notch; a status indicator goes RIGHT of it **only when the app has live state worth showing** (e.g. a sensor app's "Tap to wake" / "Shake live") — never a generic or placeholder status label or dot on every app, and leave the right strip empty when the app has no live state; page-cycle bars go in a thicker bottom frame band (below the safe box) holding prev/next buttons + page dots, never over content; no "Page 1 of 4" counters when dots show position. A framed app must contain EVERYTHING in the frame-adjusted safe area — an example calculator's bottom row was clipped by the corner curve until contained like the Woodland Calculator.

## Type, colour, touch

- One font family. `font-variant-numeric: tabular-nums` on updating numbers.
- Minimums: **labels 13px, body/status 17px, values 28px, hero 48px+**. Never go smaller — cut words.
- Text only on flat backgrounds, ≥4.5:1 contrast. Status lines: one line, ≤~30 chars.
- True black `#000` for empty space (AMOLED pixels off). Avoid large pure-white areas. Panel shifts browns pinker, greens tealer — note that final colours need an on-device check.
- Tap targets **≥48px**. **Single tap, double tap, and long-press (~650ms) all work well** — as long as the page uses the standard setup (`user-scalable=no`, `touch-action: manipulation`); double-tap only failed in the very first version of these apps, where it zoomed the page. Pointer Events, block `contextmenu`. Hidden settings via single tap, double tap, or long-press on the title.
- Deliver as a full app/Space, not an in-chat widget — widget taps don't reliably register on the Charm.

## Sensors — mandatory patterns

Available: `Accelerometer`, `Gyroscope`, `AbsoluteOrientationSensor`/`RelativeOrientationSensor` (Generic Sensor API, `{frequency:60}`), `navigator.getBattery()`, Pointer Events for multi-touch, `AudioContext`.

1. **First-touch gate (critical):** the WebView delivers **zero readings until the user's first touch**. No error fires; sensors report "waiting". You MUST ship a **Start Sensors button**: big (≥52px tall), at the top inside the safe zone, shown on every view while readings aren't flowing, labelled like `▶ Start Sensors — tap to wake`. Its tap re-kicks the start (stop + fresh sensor objects, permission request where gated, audio unlock). Hide it as soon as readings are fresh and reveal the real title in the same slot. See `examples/sensor-demo.html`.
2. **Liveness = freshness:** a feed is live only if a reading arrived within ~2s. Never latch live on the first reading. Watchdog restarts stalled feeds, driven from `requestAnimationFrame` (timers are throttled), paced ~3.5s apart, only while the page is visible. Also retry on `pageshow`/`focus`/`visibilitychange`, and try permissions-query-then-start.
3. **Pitch/roll from a complementary filter (accel + gyro):** orientation streams yaw only on the Charm. The accel angles `accelPitch = atan2(ay, √(ax²+az²))`, `accelRoll = atan2(ax, √(ay²+az²))` (degrees) are the filter's correction input only. Initialise the filter from them, then integrate gyro between corrections at alpha 0.90: pitch uses `gyro.x` with sign **−1**, roll `gyro.y` with **+** (wrong pitch sign = pitch lag + the accel/filter difference spiking during tilts); per axis, if |accel − filtered| > 6° drop alpha to 0.80 for that update. Confirmed on device Dec 6, 2026 (4.0° less jitter than accel-only). **Never `atan2(ax, az)`** — it snaps. Yaw-only readings must not suppress the filtered tilt. Full method in design guide §6.
4. Gyroscope returns rad/s — convert with `× 180/π`.
5. Shake: accel magnitude `√(ax²+ay²+az²)` > ~26 m/s², debounced ~450ms.
6. Battery needs no start: `await navigator.getBattery()`, listen to `levelchange`/`chargingchange`. Times may be `Infinity`.
7. Register legacy `devicemotion`/`deviceorientation` listeners early (in `<head>`, buffered) only as a backup source, never the sole source.
8. Diagnostics (dev builds): per-sensor state + abbreviated error *name* only, in small fixed columns inside the safe zone. Full error messages wrap and clip.

## Behaviour

- CSS transform/opacity animation, 30–60fps, pause when idle. SVG/CSS shapes; bitmaps at 2×.
- Network never blocks UI; show progress + error with retry.
- `localStorage` in try/catch, small settings only; defaults live in code. Wake lock only during long tasks.

## Before you call it done

- [ ] Corner-clipped preview: add `#stage{clip-path:inset(0 round 144px)}`, screenshot, fix anything clipped
- [ ] Safe box, camera zone, type floors, tap floors all audited
- [ ] If sensors: Start Sensors button present, freshness liveness, derived pitch/roll
- [ ] Tell the user on-device confirmation (fit + colour) is still needed — a laptop preview is not proof

## Reference files in this repo

- `muse-charm-app-design.md` — full spec (read it)
- `examples/calculator.html` — clean modern calculator to copy structure from
- `examples/sensor-demo.html` — sensor patterns to copy code from
- `assets/safe-zones.svg` — visual safe-zone diagram

- **Vibration & volume:** `navigator.vibrate()` works well on the Charm (short guarded pulses, pattern arrays, toggle if the author wants one). Web Audio does NOT honour the device system volume and a page cannot read it — route all sound through a master GainNode and set the initial audio level to 40–50% at startup; any volume settings or controls beyond that (a sound on/off toggle included) are optional and the author's choice, however they fit the app. Full code in the design guide's "Vibration & volume" section.
- **Colour scheme is mandatory to declare:** the Charm is locked to dark mode system-wide and its WebView auto-darkens undeclared pages. Every app must declare `<meta name="color-scheme" content="light only">` (or `dark only`) plus the matching CSS `color-scheme`, or its designed palette will not survive on device. See the design guide's colour-scheme section.
