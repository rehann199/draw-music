# Technical Case Study: Draw Music

Draw on a grid and hear it: strokes become notes, colours become instruments, and the result can be exported as audio or MIDI. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Draw Music is for people who want to make something musical without learning an instrument. Draw a shape, press play, and the app reads it from left to right as notes. Changing colour changes the sound.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Latency | A stroke should be audible quickly |
| Fidelity | Exports match playback |
| Limits | Drawings are capped to fit a cloud document |
| Safety | Undo and redo on every edit |


## 3. Architecture

The main parts, from the interface down: Screens; Domain; Synth and export; Storage. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Turning a wobbly stroke into music

Raw touch points are dense, noisy and uneven in time. So a quantiser snaps points to the grid, fills gaps between them, removes duplicates, merges held notes and unions overlaps. The grid removes some expressiveness, but the result always sounds intentional.

### One renderer for playback and export

If export used different code from live playback, the saved file could sound unlike the app. So synth voices are written in pure Dart and the same renderer produces the live audio and the WAV file. Writing voices by hand limits the range compared with a sample library.

### Deterministic playback timing

Tying note scheduling to widget frames makes timing drift and hard to test. So the scheduler is independent of any clock source and is driven by the player. An extra abstraction to maintain.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod` |
| Audio | `flutter_soloud` with custom Dart synth voices |
| Storage | `sqflite` with migrations |
| Firebase | App Check, Remote Config, cloud data |
| Monetisation | In-app purchases and ad mediation |
| Sharing | `share_plus` |
