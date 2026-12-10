# Muse Charm Apps — Demo & Design Guide

![Muse Charm Apps — Sensor Demo, Example Calculator, and Fidget running on the device](assets/readme-banner.png)

Build full-screen apps ("Spaces") that actually fit the **Muse Charm**: a 2″ round-cornered AMOLED you wear, with a camera cutout at the top and a touch-only WebView.

This repo is the short, practical version of everything learned building real apps on the device — screen geometry, safe zones, the notch, and the sensor quirks that will waste your afternoon if you don't know them first.

## Quick Start

1. **Send your Muse the link to this repo**
2. **Tell your Muse: "Build me a Muse Charm app........"**

![Muse Charm safe zones](assets/safe-zones.png)

## Start Building

1. **Read the 5 numbers below.** That's 90% of fitting the screen.
2. **Open an example** — [`examples/calculator.html`](examples/calculator.html) (clean layout, no sensors), [`examples/sensor-demo.html`](examples/sensor-demo.html) (sensors done right — six pages now, including a Spin pinwheel driven by the gyroscope and a tilt-theremin Sound Wave page), [`examples/fidget.html`](examples/fidget.html) (a real shipped app: vibration, Web Audio done right, and a light design that survives the Charm's locked dark mode), or [`examples/spanish-flashcards/`](examples/spanish-flashcards/) (a real shipped app: 10 levels of Spanish flashcards with recorded pronunciation audio — the one folder example, because its 132 audio clips ship as files next to the HTML). The first three are single self-contained HTML files: open in a browser, or load as a Muse Space. Spanish Flashcards loads the same way, keeping its `assets/` folder alongside the HTML.
3. **Building with an AI agent?** Point it at [`AGENTS.md`](AGENTS.md) in this repo. It contains the full spec and tells the agent to save it as a skill.
4. **Full spec:** [`muse-charm-app-design.md`](muse-charm-app-design.md) — every measurement, the notch path formula, sensor code, and a pre-ship checklist.

## The 5 numbers

| | |
|---|---|
| **Viewport** | **480 × 480 CSS px** (panel is 466×466 physical, ~330 ppi) |
| **Corner radius** | **144px** — squircle. Don't round your stage; hardware clips it. |
| **Safe box** | **Inset 48px on every side** — x 48–432, y 48–432. All readable/tappable content lives here. |
| **Camera zone** | **x 176–304, y 0–64** — keep-clear *bounding box*, tightened to hug the notch area. The actual cutout is a narrow **teardrop** with a little padding around the small circular camera — not an oval that size. Never draw a fake lens. |
| **Tap targets / type** | Taps **≥48px**. Type minimums: labels 13px, body 17px, values 28px, hero 48px. |

Plus: full-width elements only between **y 144–336** (where the sides are straight), single tap, double tap & long-press all work well (double-tap only failed in the very first version, where it zoomed the page — the standard setup in this guide disables that), and text only on flat backgrounds at ≥4.5:1 contrast. True black `#000` is free on AMOLED.

## Page setup (copy-paste)

```html
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<meta name="color-scheme" content="light only">
<link rel="icon" href="data:,">
```
The `color-scheme` line is **not optional**: the Charm is locked to dark mode system-wide (no light/auto setting exists), and its WebView auto-darkens any page that doesn't declare a scheme — a light app will render dark/inverted on the device while looking fine on a phone. Use `light only` or `dark only` to match your design. Declare it in CSS too: `:root{color-scheme: light only}`.

```css
html,body{margin:0;height:100%;background:#000;overflow:hidden;
  touch-action:manipulation;user-select:none;-webkit-user-select:none}
#stage{position:fixed;left:50%;top:50%;width:480px;height:480px;overflow:hidden}
```
```js
function fit(){ const s = Math.min(innerWidth, innerHeight) / 480;
  stage.style.transform = `translate(-50%,-50%) scale(${s})`; }
addEventListener('resize', fit); fit();
```

Before shipping, preview with `#stage{clip-path:inset(0 round 144px)}` and screenshot it. Anything clipped there is clipped on the device.

## Sensors — read this before you start

**Available:** Accelerometer, Gyroscope, Orientation (all via the Generic Sensor API at 60Hz), Battery (`navigator.getBattery()`), multi-touch (Pointer Events), and Audio (`AudioContext`).

**The trap:** the Charm WebView delivers **zero sensor readings until the user touches the screen once**. No error — sensors just sit at "waiting". Every code-only workaround fails against this gate.

**The fix that works — the Start Sensors pattern:**

- Show a big **"▶ Start Sensors — tap to wake"** button at the top of every view (in the safe zone, ≥48px tall) *while readings aren't flowing*.
- The button's real job is to **be the deliberate first touch** that unlocks the feed. Its tap should also re-kick the sensor start and unlock audio.
- Hide it the moment readings are **fresh** (arrived within the last 2 seconds), and show your real title in its place.
- Liveness = freshness, never a latch on the first reading — a feed can deliver once, stall, and leave you showing "live" with frozen values.

**Two more gotchas:**

- The orientation sensor streams **yaw only** on the Charm. Derive pitch/roll from the accelerometer: `pitch = atan2(ay, √(ax²+az²))`, `roll = atan2(ax, √(ay²+az²))`. Never `atan2(ax, az)` — it snaps edge-to-edge when upright.
- Gyroscope values come in rad/s — multiply by `180/π` for °/s.

Full code for all of this is in [`examples/sensor-demo.html`](examples/sensor-demo.html) and §6 of the [design guide](muse-charm-app-design.md).

## Repo layout

```
README.md                    ← you are here (concise guide)
AGENTS.md                    ← instructions for AI agents building Charm apps
muse-charm-app-design.md     ← full measured spec + sensor guide
examples/
  calculator.html            ← clean modern calculator, no sensors
  sensor-demo.html           ← tilt / gyro+shake / touch / battery, Start Sensors pattern
  fidget.html                ← vibration + Web Audio, light design in locked dark mode
  spanish-flashcards/        ← 10-level Spanish flashcards, recorded audio clips in assets/
assets/
  safe-zones.png             ← the diagram above (rendered from the SVG, with Joshua's Muse avatar)
  safe-zones.svg             ← the diagram source
```

## Examples

### Calculator
A clean, modern calculator — intentionally *not* themed, so you can copy its structure for any app. Shows: safe-box layout without a frame, auto-shrinking display type, ≥48px keys, tabular numbers, pointer-event keys, desktop keyboard support for testing.

The framed geometry in this guide was locked from two apps confirmed perfect on the real device (Dec 6, 2026): the Woodland Calculator (12px frame, pad x 66–414, y 52–428) and the Charm Speed Test (10px rim, tiles x 66–414) — their teardrop notch path is the one in §4 of the design guide, copied verbatim. **Any border, rim, or bevel that crosses the top centre counts as a frame** and must dip as that teardrop — a straight rim across the top centre gets cut off by the camera (see §4's classification rule).

### Sensor Demo
Four pages — Bubble Level, Motion Lab (gyro + shake), Touch Pad (multi-touch painting), Battery — in the same clean style. Shows: Generic Sensor API setup, the Start Sensors button, freshness-based liveness with an rAF watchdog, derived pitch/roll, per-sensor diagnostics (state + error *name* only, so it fits the small screen), and the Battery API.

### Spanish Flashcards
A real shipped app, built and tested on the Charm: 10 levels of Spanish flashcards (132 cards), from basics to real conversation — level 1 is everyday words, levels 2–3 everyday interactions, 4–6 daily-life sentences, 7–8 opinions and descriptions, and 9–10 open conversation. One big card at a time: tap to flip for the English meaning and a phonetic hint, tap the speaker to hear it pronounced. Any level is selectable at any time (finished levels just get a checkmark — nothing is locked).

The lesson worth copying: **pronunciation is 132 bundled recorded clips, not device text-to-speech.** `speechSynthesis` was silent on the real Charm, so each card plays a recorded clip fetched and decoded with `decodeAudioData`, routed through one master `GainNode` at 0.45 (Web Audio ignores system volume), with the `AudioContext` created/resumed inside the speaker-tap gesture. That's why this example is a folder — [`examples/spanish-flashcards/spanish-flashcards.html`](examples/spanish-flashcards/spanish-flashcards.html) plus `assets/*.mp3` — instead of a single file. See [`examples/spanish-flashcards/README.md`](examples/spanish-flashcards/README.md) for how to test it.
