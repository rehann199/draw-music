# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Turning a wobbly stroke into music

**Problem**
Raw touch points are dense, noisy and uneven in time.

**Engineering approach**
A quantiser snaps points to the grid, fills gaps between them, removes duplicates, merges held notes and unions overlaps.

**Trade-offs**
The grid removes some expressiveness, but the result always sounds intentional.

**Outcome**
A quick sketch plays back as a clean phrase.

---

## 2. One renderer for playback and export

**Problem**
If export used different code from live playback, the saved file could sound unlike the app.

**Engineering approach**
Synth voices are written in pure Dart and the same renderer produces the live audio and the WAV file.

**Trade-offs**
Writing voices by hand limits the range compared with a sample library.

**Outcome**
What you hear is what you export, and the audio code is testable.

---

## 3. Deterministic playback timing

**Problem**
Tying note scheduling to widget frames makes timing drift and hard to test.

**Engineering approach**
The scheduler is independent of any clock source and is driven by the player.

**Trade-offs**
An extra abstraction to maintain.

**Outcome**
Playback logic can be tested without a device or real time.
