# Spanish Flashcards — Muse Charm example

A Spanish flashcard app for the Muse Charm, built to this repo's guide
(480×480 stage, 48px safe box, camera keep-clear zone, declared
`color-scheme`) and tested on a real Charm.

Created by Francisco Saravia ([@frafrichile](https://github.com/frafrichile)), December 2026.

## What it is

- **10 levels, 132 cards.** Level 1 is everyday basics; levels 2–3 are
  everyday interactions; 4–6 are daily-life sentences; 7–8 are opinions and
  descriptions; 9–10 are real conversation (e.g. *"¿Qué crees que sienten
  las nubes?"* — "What do you think the clouds feel?").
- **One big card at a time.** Tap the card to flip it for the English
  meaning, a phonetic hint, and a short "when you'd say this" note.
- **Tap the speaker to hear it.** Every card has a recorded pronunciation
  clip (slow, clear Mexican Spanish).
- **Any level, any time.** Tap the "Nivel" chip to jump to any level.
  Finished levels get a checkmark; nothing is locked.
- Prev/next, shuffle, card counter, gentle haptics, progress remembered
  between visits (`localStorage`, in try/catch).

## Why this example is a folder, not a single file

The other examples are single self-contained HTML files. This one ships as
`spanish-flashcards.html` plus `assets/` (132 MP3 clips) because the audio
**is** the app:

- Device text-to-speech (`speechSynthesis`) was **silent on the real
  Charm** — no error, just no voice. Don't rely on it for Charm audio.
- The working recipe, proven on-device: bundled recorded clips, fetched and
  decoded with `decodeAudioData`, played through **one master `GainNode`
  at 0.45** (Web Audio ignores the device system volume), with the
  `AudioContext` created/resumed inside the speaker-tap gesture.
  `speechSynthesis` remains only as a last-resort fallback if a clip fails
  to load, and no `<audio>` element is used as the playback path.
- A single-file export that drops the clips produces a silent app, so the
  clips travel with the HTML.

Clip naming: `assets/w01.mp3`–`w24.mp3` are the level-1 words;
`assets/l<level>c<card>.mp3` (e.g. `l9c01.mp3`) are levels 2–10.

## How to test it

1. **As a Muse Space (the real test):** send your Muse this repo and ask
   it to build/load the Spanish Flashcards example from
   `examples/spanish-flashcards/`, keeping the `assets/` folder alongside
   the HTML so the clips resolve. Then open it on the Charm.
2. **In a desktop browser:** serve the folder over HTTP (clips are
   `fetch()`ed, so `file://` may block them), e.g. from this folder:
   `python3 -m http.server`, then open
   `http://localhost:8000/spanish-flashcards.html` at a 480×480 viewport.
3. **On the Charm:** tap the speaker on the first card (*hola*) — you
   should hear the pronunciation. Flip the card, jump to level 9 with the
   "Nivel" chip, and try the clouds question.

Final colours and fit always need an on-device check; a laptop preview is
not proof.
