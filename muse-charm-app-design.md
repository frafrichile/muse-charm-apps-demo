# Muse Charm — Full-Screen App Design Guide

> Give this file to any agent building a full-screen app ("Space") for the Muse Charm.
> Every number here was measured on the real device. Last updated Dec 6, 2026 with sensor findings from the Charm Sensor Playground.

## 1. Display at a glance

| | |
|---|---|
| Panel | 2" AMOLED, **466×466 physical px**, ~330 ppi |
| Viewport | **480×480 CSS px**, square (1 CSS px ≈ 0.97 device px) |
| Runtime | Android 16 WebView (UA contains `Muse Charm`) |
| Shape | Squircle — corners round off at a **144px radius** |
| Camera | Small circular lens, top-center. Keep-clear **bounding box 150px wide × 58px deep** — the actual cutout is a much narrower **teardrop** (§4), not an oval that size |
| Colours | True black `#000` is free (pixels off). Panel shifts warm browns pinker, greens more teal. Avoid large pure-white areas. |
| Rating | IP54 splash-resistant — not waterproof |

**Do not confuse with the Muse Gadget:** that screen is 368×448. The Charm is 480×480.

## 2. Page setup — copy this exactly

```html
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<link rel="icon" href="data:,">
```
```css
html,body{margin:0;height:100%;background:#000;overflow:hidden;
  touch-action:manipulation;user-select:none;-webkit-user-select:none;
  -webkit-tap-highlight-color:transparent}
#stage{position:fixed;left:50%;top:50%;width:480px;height:480px;overflow:hidden}
```
```js
const stage = document.getElementById('stage');
function fit(){ const s = Math.min(innerWidth, innerHeight) / 480;
  stage.style.transform = `translate(-50%,-50%) scale(${s})`; }
addEventListener('resize', fit); fit();
document.addEventListener('contextmenu', e => e.preventDefault());
```

Why:
- `width=device-width` already resolves to 480 on the Charm. Don't hard-code `width=480`.
- Fixed, translate-centred stage is reliable in this WebView. Flex/grid centring is not.
- `data:` favicon stops a failing favicon request on cellular.
- Don't round the stage's own corners — hardware clips them. Let backgrounds run edge-to-edge.

## 3. Safe zones

**The principle: safe zone first, outside space for chrome — guided, not forbidden.** Main content — everything the user reads, and every primary action — lives in the safe box. The space outside it is not dead, though: used well, it holds app *chrome* (status, page names, page-cycle bars, frames) so chrome never covers content — and **interactive elements may live there too, when it's done thoughtfully and carefully** (the bottom frame's page buttons are exactly that). Used badly, it clips. The guidance that keeps it good:

- Outside space is for **chrome and carefully placed interactive elements** — never data or body text. An interactive element there still needs its full ≥48px tap target, must clear the corner curve with margin, and must not be the app's only way to do something critical.
- **Beside the notch** (y 0–64): justify elements TO the notch — anchored **just ~11px in from where the notch border runs at that height** (the teardrop narrows as it descends, so its border at y ~22–38 is ~x 185 / ~x 295 — anchors ~x 174 / ~x 306, moved ~35% closer to the notch than the first pass; anchoring at the old keep-clear edges sat visibly too far away), content extending outward toward the screen edge. Or centre the element in its side section (screen edge → notch border) when it clears the corner curve at that height. See "Chrome lives outside the safe box" in §4.
- **Bottom edge:** a thicker bottom frame band (below the safe box) may hold prev/next buttons and page indicators; inset round buttons toward the centre (~76px side padding) so the corner curve clears them.
- **Everywhere else outside the box**, respect the corner curve: use the inset table/formula below, and check the corner-clipped preview before shipping. If an element can't clear the curve with margin, it belongs back in the safe box.


```
        0        176   304       480
   0    ┌──────────[ camera ]──────┐   <- y 0-64: keep x 176-304 clear
        │  ╭──────────────────╮    │
  48    │  │  SAFE BOX        │    │   <- inset 48px on every side
        │  │  x 48-432        │    │      x 48-432, y 48-432
 144    ├──┤  y 48-432        ├──┤   <- y 144-336: full-width OK
        │  │                  │    │      (sides are straight here)
 336    ├──┤                  ├──┤
        │  │                  │    │
 432    │  ╰──────────────────╯    │
 480    └──────────────────────────┘
```

- **Readable / tappable content:** inside **48px inset** — x 48–432, y 48–432.
- **Camera zone:** keep **x 176–304, y 0–64** clear of anything that matters. This box is the keep-clear bounding box, tightened to hug the notch area — the teardrop cutout inside it is still narrower (§4).
- **Full-width elements:** only between **y 144–336**, where sides are straight.
- **Exact corner inset** for a row `d` px from top/bottom: `inset = 144 − √(144² − (144 − d)²)`

  | d | 20 | 40 | 60 | 80 | 100 | ≥144 |
  |---|---|---|---|---|---|---|
  | min side inset | 71 | 44 | 27 | 15 | 7 | 0 |

- Rounded cards near top/bottom need ~54px side insets so their own corners clear the curve.
- **Test before shipping:** add `#stage{clip-path:inset(0 round 144px)}`, screenshot it. Anything cut there will be cut on device.

### Frames shrink the safe area

If you draw a border/frame following the screen edge:
- Inner corner radius = `144 − frame width`.
- Content must clear the frame's *inner* curve, not the screen's.
- Check every corner element: `distance(element corner-centre, curve centre) + element radius ≤ inner radius − 8`
  Curve centres: (144,144), (336,144), (144,336), (336,336). Inner radius = `144 − frame − border`.
- Worked example: 12px frame + 4px border → inner radius 128 → a 4-column keypad fits at x 66–414, y 52–428.

## 4. Camera notch — a teardrop, not an oval

The camera is a **small circular lens near the top centre**. **Never draw a fake lens or camera dot in an app** (the schematic circle in the diagram is only to show where the real one sits).

Two different things are easy to confuse — keep them separate:

1. **Keep-clear bounding box: 128px wide × 64px deep** (x 176–304, y 0–64). This is just the rectangle to keep content out of, tightened (Dec 6, 2026) to hug the notch area: the teardrop at working heights spans ~x 185–295, so the box is that plus ~10px of padding. (It started at 150 wide, x 160–320 — too much empty margin on both sides.) It is **NOT** the size or shape of the cutout — do not draw an oval, pill, or rectangle of it. The drawn teardrop's top strip (y < 14) still spans x 165–315, but only frame/border ever lives in that strip.
2. **The actual frame dip: a teardrop (bell) shape.** If the app has a frame, the frame dips around the camera as one smooth teardrop:
   - Widest at the frame's inner line: **150px wide** (x 165–315 in the reference apps).
   - It **tapers quickly** as it goes down, narrowing to a soft point at the centre bottom — so the filled area is far narrower than the bounding box, with **only a little padding around the circular camera**.
   - Bottom point: **46px below the frame's inner line** (58px from the top edge in the 10–12px-frame reference apps).
   - Shoulders curve in. No rectangle, no oval, no square or rounded-box corners.
   - Fill with the frame's own texture. Use a full-size (480×480) layer clipped with `clip-path: path()`, so its texture lines up exactly with the frame.
   - If the frame has a border line, draw it along the same curve as an SVG stroke, so the line runs unbroken into the dip and back out.

**Exact path from the confirmed reference apps** — copy this verbatim for a 10px rim (Speed Test), and see the formula below for other frame widths:

```
fill:   M165 0 L165 12 C198 12 194.7 58 240 58 C285.3 58 282 12 315 12 L315 0 Z
stroke: M145 12 L165 12 C198 12 194.7 58 240 58 C285.3 58 282 12 315 12 L335 12
```

General form, with `y = frame + 2` (the border's centre line), `d = y + depth`, `a = 240 − width/2`, `b = 240 + width/2` and `k = width × 0.22`:

```
fill:   M a 0  L a y  C a+k y, a+.9k d, 240 d  C b−.9k d, b−k y, b y  L b 0 Z
stroke: M a−20 y  L a y  (same two curves)  L b+20 y
```

Without a frame, just keep the camera zone empty — no dip needed.

In the safe-zones diagram (`assets/safe-zones.svg`) the same curve is drawn starting at the **top edge of the device (y=0)** — shoulders flowing straight into the edge, with no rectangular step or strip at the ends. In a framed app the strip above the inner line is the frame itself, so no step shows there either; a step only appears when the dip is drawn standalone with the frame-line strip left on.

**What counts as a frame — the classification rule (clarified Dec 6, 2026):** ANY border, rim, bevel, outline, or decorative band that **crosses the top centre** (the camera zone, x 176–304) counts as a frame for notch purposes — no matter what it is called, how thin it is, or whether it is described as an "inset rim" rather than a frame. It must dip around the camera as the teardrop above, or stop short of the camera zone entirely. There is no third option: a straight border/rim drawn across the top centre WILL be cut off by the real camera lens sitting on top of it. (This exact mistake shipped once: a builder treated a top border as an inset rim, ran it straight across, and the notch cut it off on device.) Calling an element a rim, bevel, trim, or shell does not exempt it — if it crosses the top centre, it is a frame.


### Confirmed reference implementations (on device, 2026-12-06)

The **Woodland Calculator** and the **Charm Speed Test** were confirmed by the device owner on 2026-12-06 to look perfect on the real Charm — their borders, padding, teardrop notch, and large-curved-corner framing match the device exactly. **They generally follow this spec because the spec's framed-app geometry was locked from them. Treat them as the reference implementations for framed apps and copy their geometry:**

- **Calculator:** 12px wood frame, 4px field border, inner radius `144 − 12`; notch generated with `frame=12, width=150, depth=46` (y=14, bottom=60); content pad at **x 66–414, y 52–428** — the frame-adjusted safe area in §3.
- **Speed Test:** 10px rim, 4px field border, inner radius `144 − 10`; notch path above verbatim (y=12, bottom=58); result tiles at **x 66–414**; numbers only on flat dark plates.

### Chrome lives outside the safe box (learned Dec 6, 2026, from the example apps)

The safe box is for **content and data**. App chrome that doesn't need reading at a glance should live in the dead space outside it, so it never covers data:

- **Beside the notch:** the strips left and right of the camera zone (x < 176 and x > 304, y 0–64) are otherwise wasted. Put small chrome there — e.g. the current page/test name on the **left** of the notch. The strips are general chrome space, not a sensor-status slot: the **right** strip can hold whatever the app needs there — a live status, an icon, a button, the time, or nothing at all — the app author's choice. It is never a default: never put a generic or placeholder status label or dot there just to fill it, and leave a strip empty when nothing belongs in it.
- **Page-cycle bar in a thicker bottom frame:** give multi-page apps a thicker bottom frame band (below the safe box, roughly y 402–480) that holds the prev/next buttons **and** the page indicators. The cycling chrome sits in the frame, not over the page, so it never covers sensor data or content.
- **No "Page 1 of 4" counters** when page indicators (dots) already show position — the counter is redundant. Name the page/test if useful; don't number it.
- **A framed app must contain EVERYTHING inside the frame-adjusted safe area** (§3: x 66–414, y 52–428 for a 12px frame). The unframed 48px box is not enough once a frame exists: the example calculator's bottom key row was clipped by the corner curve until its content was contained the way the Woodland Calculator contains its keypad.
- **Justify notch-side elements TO the notch:** anchor each element **just ~11px in from where the notch border runs at the element's height** — the teardrop narrows as it descends, so at y ~22–38 its edges are ~x 185 / ~x 295 (anchors ~x 174 / ~x 306, moved ~35% closer than the first pass), NOT the keep-clear box edges, which sit visibly too far from the notch. Content extends outward toward the screen edge (left element right-aligned, right element left-aligned). Alternatively, centre the element in its side section (screen edge → notch border) when it clears the corner curve at that height. Anchoring at the screen edges instead strands short content far from the notch and clips long content at the curve.
- **Outer edge limits for notch-side chrome (Dec 7, 2026, Dice Roller):** the title on the left and the status on the right already sit about as far toward their corners as they can without being cut off — their outer insets (**18px** from the screen edge) are the limits. Never push a header element further out than that; it guarantees nothing falls off the screen.
- **Centring a short notch-side element (Dec 7, 2026):** a shorter element (e.g. a short status label) usually looks better *centred in its half* of the header rather than notch-hugged. This is the **app author's choice** per app, not a global rule. There is a clean way to calculate it — measure the element's rendered width at runtime (e.g. `getBoundingClientRect()` after load / on text change) and centre it within its half — so it adapts automatically when the text length changes (e.g. "Tap to wake" → the shorter "Shake live"). No hand-tuned per-element offsets needed.
- **Inset the bottom frame's round buttons toward the centre:** buttons at the far edges of the bottom band get clipped by the corner curve — give the band generous side padding (~76px) so the buttons sit clear of the curve.
- **When a frame is added, shift the main items to fit inside it:** content crossing the centre must start below the notch dip's bottom point (+ margin), and the layout's height must be budgeted to the frame-adjusted safe area — fixed min-heights on grid/flex children (e.g. 48px keys × 5 rows) can exceed the budget and push the last row over the frame. The Woodland Calculator is the reference for a framed layout that fits.

## 5. Type, colour, touch

**Type — one family, `tabular-nums` on updating numbers:**
| Text | Minimum |
|---|---|
| Labels | 13px |
| Body / status | 17px |
| Values | 28px |
| Hero numbers | 48px+ |

Never go smaller — cut words instead. Text only on flat backgrounds, ≥4.5:1 contrast. Status lines: one line, ≤~30 chars.

**Touch — touch only, no hover/keyboard:**
- Tap targets **≥48px**.
- Single tap, **double tap**, and long-press (~650ms) all work well — **provided the page is set up per §2** (`user-scalable=no` in the viewport and `touch-action: manipulation`). Double-tap only failed in the very first version of these apps, where the WebView interpreted it as a page-zoom gesture; with zoom disabled in the standard setup, double-taps register fine and are used in the shipped apps.
- Use Pointer Events (`pointerdown/up/cancel`), block `contextmenu`.
- Hidden settings: single tap or double tap on the title, or long-press.

**Performance:**
- CSS transform/opacity animation at 30–60 fps. Pause idle animation.
- SVG/CSS shapes stay sharp. Bitmaps at 2×.
- Network never blocks UI — show progress + error with retry.
- `localStorage` in try/catch, small per-device settings only. Defaults live in code.

## 6. Sensors — what exists and how to use them

### Available sensors

| Sensor | API | What you get | Notes |
|---|---|---|---|
| Accelerometer | `new Accelerometer({frequency:60})` | x, y, z in m/s² incl. gravity | Primary tilt + shake source |
| Gyroscope | `new Gyroscope({frequency:60})` | x, y, z in rad/s → ×180/π for °/s | Spin / rotation |
| Orientation | `AbsoluteOrientationSensor` / `RelativeOrientationSensor` | quaternion | **On the Charm it streams yaw (compass) only** — beta/gamma are effectively absent. Derive pitch/roll from accelerometer (below). |
| Battery | `navigator.getBattery()` | level, charging, chargingTime, dischargingTime | No start/permission needed |
| Touch | Pointer Events on elements | multi-touch points, pointerType | Reliable. Also listen to raw Touch Events as fallback |
| Audio | `AudioContext` | oscillator / analyser | Must be created/resumed after a user gesture |
| Legacy | `devicemotion` / `deviceorientation` events | accel + rotationRate | Present but unreliable as sole source — register early listeners in `<head>` if you use them as a backup |

There is **no** ambient light, proximity, or magnetometer-as-compass-heading you should depend on beyond the orientation yaw.


> **Compass / magnetometer — confirmed NOT available on the Charm (Dec 6, 2026):** a compass app that worked on a phone delivered no magnetic heading on the Charm — Magnetometer, absolute orientation, and legacy compass events gave no north-referenced heading, while accelerometer/gyroscope worked fine. The orientation yaw is not magnetic north. **Do not build compass apps for the Charm, and do not promise heading.** If an app needs direction, it can only show relative rotation from the gyroscope.

### ⚠️ The #1 sensor lesson: nothing flows until the first touch

**Confirmed on device Dec 6, 2026:** the Charm WebView delivers **zero sensor readings until the user touches the screen once**. This is a platform user-activation gate, not a bug in your code.

Symptoms:
- All sensors report state `waiting` — **no error** (`NotAllowedError`, etc. never fires).
- Starts appear to succeed, diagnostics show no failure, values just sit at defaults.
- The instant the user taps anywhere, readings start flowing at full rate.

Every in-page workaround was tried and fails against this gate: early `<head>` listeners, restarts, focus requests, permissions-query-then-start, lifecycle kicks on `pageshow`/`focus`/`visibilitychange`. They are still worth including for robustness, but none removes the gate.

**Required pattern — the Start Sensors button:**

```html
<button id="startBtn">▶ Start Sensors <small>tap to wake</small></button>
```
```css
/* Big, at the top, inside the safe zone, ≥48px tall.
   Visible ONLY while readings aren't flowing. */
#startBtn{position:absolute;left:48px;right:48px;top:92px;height:52px;z-index:30;
  border-radius:16px;font-size:20px;font-weight:900}
#stage.sensors-live #startBtn{opacity:0;visibility:hidden;pointer-events:none}
#stage:not(.sensors-live) #pageTitle{opacity:0} /* title takes the same slot once live */
```
```js
startBtn.addEventListener('click', () => {
  // The tap itself IS the unlock. Also do a real re-kick:
  tryPermission();          // DeviceMotionEvent.requestPermission where gated
  stopSensors(); startSensors();
  ensureAudio();            // AudioContext unlocks on the same gesture
});
```

Rules:
1. Show it on **every page/view** while sensors aren't live, at the top in the safe zone.
2. Its job is mostly to *be* the deliberate first touch — be honest in comments about that.
3. Hide it the moment readings are **fresh** (see liveness below), and reveal the real title/content in its place.
4. Never claim "sensors live" from a single reading. See liveness.

This pattern was confirmed working great by the device owner on Dec 6, 2026. Reuse it in every sensor app.

### Starting sensors correctly

```js
let accel, gyro, orient;
function startSensors(){
  if (window.Accelerometer){
    accel = new Accelerometer({frequency:60});
    accel.addEventListener('reading', () => noteAccel(accel.x, accel.y, accel.z));
    accel.addEventListener('error', e => { /* e.error.name tells you why */ });
    accel.start();
  }
  if (window.Gyroscope){
    gyro = new Gyroscope({frequency:60});
    gyro.addEventListener('reading', () => {
      const R2D = 180/Math.PI;
      noteGyro(gyro.x*R2D, gyro.y*R2D, gyro.z*R2D);
    });
    gyro.start();
  }
  const OS = window.AbsoluteOrientationSensor || window.RelativeOrientationSensor;
  if (OS){
    orient = new OS({frequency:60});
    orient.addEventListener('reading', () => { /* quaternion → yaw only on Charm */ });
    orient.start();
  }
}
```

Also try a **permissions-query-then-start** sequence for robustness:
```js
// Query first, start inside the promise continuation — helps on some WebViews
Promise.all(['accelerometer','gyroscope','magnetometer'].map(n =>
  navigator.permissions?.query({name:n}).catch(()=>null)
)).then(() => startSensors());
```

### Liveness is freshness, not a latch

A sensor set started before the WebView has focus may deliver one or two readings then stall. Latching `live = true` on the first reading leaves the UI saying "live" with frozen values — this was a real bug.

```js
const fresh = t => !!t && (performance.now() - t < 2000);
let accelT = 0;
function noteAccel(x,y,z){ accelT = performance.now(); /* ... */ }
const isLive = () => fresh(accelT); // check every frame
// Watchdog: if not fresh for >3.5s and page is visible, stop + restart with fresh objects.
// Drive the watchdog from requestAnimationFrame, not setInterval —
// timers are throttled in this WebView, rAF is not while the page paints.
```

### Pitch & roll: complementary filter over accel + gyro (do this, not orientation beta/gamma)

**Confirmed on device Dec 6, 2026:** a complementary filter beat accel-only pitch/roll — in a Hold Still test the filtered values had **4.0° less jitter** than the accel-only values, and alpha **0.90** felt best. Accel-only is absolute but noisy (every hand tremor lands in the angle); pure gyro integration is smooth but drifts; the filter blends them — gyro integrates between readings, the accel gravity angle continuously pulls it back to true.

Step 1 — the accel gravity angles are the filter's **correction input only** (they are no longer the output):

```js
accelPitch = Math.atan2(ay, Math.sqrt(ax*ax + az*az)) * 180/Math.PI;
accelRoll  = Math.atan2(ax, Math.sqrt(ay*ay + az*az)) * 180/Math.PI;
```

Step 2 — **initialise the filter from the accel angles on the first reading**, then on each gyro reading (gyro converted to °/s, `dt` in seconds, clamped):

```js
var alphaP = Math.abs(accelPitch - filtPitch) > 6 ? 0.80 : 0.90;
var alphaR = Math.abs(accelRoll  - filtRoll ) > 6 ? 0.80 : 0.90;
filtPitch = alphaP * (filtPitch + (-gyro.x) * dt) + (1 - alphaP) * accelPitch;
filtRoll  = alphaR * (filtRoll  + ( gyro.y) * dt) + (1 - alphaR) * accelRoll;
```

- **Pitch gyro sign is −1 (`-gyro.x`); roll is `gyro.y` with sign +.** With the wrong pitch sign the filter integrates away from the true angle while you tilt: the symptom is pitch lagging more than roll, with the accel-vs-filter difference spiking big during the motion and only settling back once the new angle is held. With the sign flipped, the difference stays small during motion (confirmed on device Dec 6, 2026).
- **Adaptive catch-up:** per axis, when `|accel − filtered| > 6°` the effective alpha drops to **0.80** for that update, so the filter settles fast after a move instead of creeping back; at or below 6° use alpha **0.90**.
- One shared filtered `pitch()` / `roll()` should feed every page that needs tilt.

**Never use `roll = atan2(ax, az)`** — it snaps between ±90° whenever `az` crosses zero, which is the normal upright case. The bubble/theremin will jump edge-to-edge. The magnitude form above is the fix for the correction input.

Yaw-only orientation readings must **not** suppress the filtered tilt. Only a reading that actually carries beta/gamma may override it, and only briefly (~1s).

### Shake detection

```js
const mag = Math.sqrt(ax*ax + ay*ay + az*az); // ~9.8 at rest
if (mag > 26 && Date.now() - lastShake > 450) { /* a shake */ }
```

### Battery

```js
const b = await navigator.getBattery();
b.level; b.charging; b.chargingTime; b.dischargingTime; // seconds, may be Infinity
b.addEventListener('levelchange', update); b.addEventListener('chargingchange', update);
```

### Diagnostics worth shipping in dev builds

Show each sensor's state + abbreviated error name only (full messages wrap and clip the small screen):
`accel: live / waiting / NotReadable` etc. Keep it to error *names*, in small fixed columns inside the safe zone. This is how the first-touch gate was identified: all three said `waiting` with no error.

## 7. Fit panel (optional, only if asked)

For edge-hugging graphics, a hidden panel can adjust `--corner` (144), frame width, notch width (150) and depth with ± buttons (≥48px), saved to `localStorage`, opened by single tap on the title. Once a fit is confirmed on device, bake the values into code defaults. **Do not add a fit panel, FIT button, or title-tap handler unless the project asks for one** — several shipped apps have locked geometry with the panel deliberately removed.

## 8. Pre-ship checklist

- [ ] 480×480 stage, fixed + translate-centred, `width=device-width`
- [ ] All content inside 48px safe box (or frame-adjusted safe area)
- [ ] Camera zone x 176–304, y 0–64 clear; no fake lens drawn
- [ ] Type floors met (13 / 17 / 28 / 48px); tap targets ≥48px
- [ ] Gestures use single tap, double tap, or long-press (page set up with zoom disabled, per §2)
- [ ] Corner-clipped preview (`clip-path:inset(0 round 144px)`) screenshotted and clean
- [ ] If sensors used: Start Sensors button present on every view, hides on fresh readings, pitch/roll from the complementary filter (accel + gyro, alpha 0.90)
- [ ] Tested on the real device for colour shift and fit — laptop preview is not proof

## 9. Example apps in this repo

- `examples/calculator.html` — clean modern calculator. No sensors. Shows safe box, keypad sizing, tabular numbers, frame-free layout.
- `examples/sensor-demo.html` — 4-page sensor demo (Tilt, Gyro/Shake, Touch, Battery). Shows the Start Sensors pattern, Generic Sensor API at 60Hz, complementary-filter pitch/roll, and freshness-based liveness.

## Colour scheme — the Charm WebView auto-darkens light pages (learned Dec 6, 2026)

A light pastel app rendered **light on a phone but dark/inverted on the Charm**: the Charm is **locked to dark mode system-wide — there is no light or auto theme setting on the device** (confirmed by the owner Dec 6, 2026), and its Android WebView applies forced auto-darkening to pages that don't declare a colour scheme. Declaring `color-scheme` in the app is therefore the ONLY way an app can show a light design. The fix, confirmed on device, is to declare light explicitly in every app that has a designed palette:

```html
<meta name="color-scheme" content="light only" />
```
```css
:root{ color-scheme: light only; }
```

Use `dark only` the same way for a deliberately dark app. Never leave `color-scheme` undeclared — the WebView will recolour the page to match the device theme and the designed palette will not survive.

## Vibration & volume (learned Dec 6, 2026, from the Fidget app)

### Vibration — `navigator.vibrate()` works well on the Charm ✅

Confirmed on device: the Fidget app's haptics feel great. Implementation that worked, copied from that app:

```js
var hapticOn = true;
function buzz(pattern){
  if(!hapticOn) return;
  if(navigator.vibrate){ try{ navigator.vibrate(pattern); }catch(e){} }
}
buzz(18);          // single short tap — button pop
buzz(8);           // tiny tick — knob detent / step
buzz([22,30,22]);  // pattern: vibrate 22ms, pause 30ms, vibrate 22ms — switch clack
navigator.vibrate(0); // cancel any running pattern
```

Rules:
- **Guard it** (`if(navigator.vibrate)` + try/catch) — support varies, failure must be silent.
- **Short pulses:** 8–30ms for UI feedback. Long buzzes feel cheap and drain battery.
- **Patterns are arrays:** `[on, off, on, …]` in ms — use them to give different controls distinct feels (one tap for a button, double-tap for a switch).
- A haptics on/off toggle is the pattern the Fidget app uses (with one confirmation buzz when it is turned back on) — whether to include one is the app author's choice, like the other controls.
- No permission or first-touch unlock is needed for vibration (unlike sensors and audio).

### Volume — Web Audio does NOT honour the Charm's system volume ⚠️

Observed on device: a Web Audio app played at **100% regardless of the device volume setting**. A web page **cannot read or control the Android system volume**, so "follow the system volume" is not available to Charm apps. Instead:

- **Route EVERY sound through one master GainNode** — never connect a source straight to `ac.destination`:
  ```js
  var master = ac.createGain(); master.gain.value = masterVol; master.connect(ac.destination);
  // every tone/noise gain node connects to `master`, not `ac.destination`
  ```
- **Set the initial audio level to 40–50% when the app starts** (master gain 0.4–0.5) — full volume on a small speaker at close range is harsh. The other shipped apps do the equivalent by capping per-sound gains low (Sensor Playground peaks ~0.22; Fidget originally ran 0.32 layered tone+noise straight to the output, which is why it stood out as blasting).
- **Volume settings/controls are the app author's choice:** the only baseline is setting the initial audio level to 40–50% at startup. Whether to give the user any volume settings or controls at all — including a sound on/off toggle — and how to build them is up to each app; incorporate them however fits the app's design.
- Per-sound gains (e.g. 0.10 tick, 0.32 pop) are *relative* levels under the master — keep them modest and let the master do the scaling.
- Create/resume the AudioContext inside a user gesture (the first-touch pattern again), or sounds will silently not play.
