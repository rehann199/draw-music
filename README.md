<div align="center">

<img src="assets/branding/app-icon.png" alt="Draw Music app icon" width="110" />

# Draw Music

**Draw on a grid and hear it: strokes become notes, colours become instruments, and the result can be exported as audio or MIDI.**

**Android**<br/>
Flutter · Dart · Riverpod · SoLoud · SQLite

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<table>
  <tr>
    <td><img src="assets/screenshots/draw-music-canvas.webp" width="250" alt="Drawing canvas with a heart and a row of note dots" /></td>
    <td><img src="assets/screenshots/draw-music-instruments.webp" width="250" alt="A drawn flower with instrument choices for each colour" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Live App

<p>
  <a href="https://play.google.com/store/apps/details?id=co.fwglobal.drawmusic"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

On Google Play as **Draw To Music: Drawing Sounds**.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Draw Music](https://futurewatch.co/contact?type=product&ref=draw-music) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co). |
<!-- fw-sale:end -->

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A drawing canvas that doubles as a simple music composer |
| **Platform** | Android (Flutter) |
| **Input** | Freehand strokes on a note grid, with undo and redo |
| **Sound** | Synthesised voices chosen per colour, with scale, root note and tempo controls |
| **Export** | WAV audio and MIDI files, shared through the system sheet |
| **Languages** | 20 interface languages |
| **Code size** | About 40k lines of Dart, with 31 test files |


## Live Product Showcase

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/draw-music-canvas.webp" width="220" alt="Drawing canvas with a heart and a row of note dots"/><br/><sub><b>Canvas</b><br/>Strokes become notes</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-instruments.webp" width="220" alt="A drawn flower with instrument choices for each colour"/><br/><sub><b>Instruments</b><br/>A colour per sound</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-export.webp" width="220" alt="Playback controls with a tempo slider and Save button"/><br/><sub><b>Playback and export</b><br/>Tempo, loop and save</sub></td>
    <td align="center"><img src="assets/screenshots/draw-music-templates.webp" width="220" alt="Template cards such as Butterfly and Snail Spiral"/><br/><sub><b>Templates</b><br/>Start from a shape</sub></td>
  </tr>
</table>

## Key Features

- **Draw to compose.** A stroke is quantised to the grid and plays as a melody.
- **Sounds by colour.** Each colour carries its own instrument; a sound wheel groups them by category.
- **Musical controls.** Scale, root note, tempo and loop.
- **Templates.** Ready-made shapes to play with and edit.
- **Export and share.** WAV and MIDI output.
- **Saved drawings.** Stored locally, with cloud backup support.

## Engineering Highlights

### Turning a wobbly stroke into music
- **Problem:** raw touch points are dense, noisy and uneven in time.
- **Approach:** a quantiser snaps points to the grid, fills gaps between them, removes duplicates, merges held notes and unions overlaps.
- **Outcome:** a quick sketch plays back as a clean phrase.

### One renderer for playback and export
- **Problem:** if export used different code from live playback, the saved file could sound unlike the app.
- **Approach:** synth voices are written in pure Dart and the same renderer produces the live audio and the WAV file.
- **Outcome:** what you hear is what you export, and the audio code is testable.

### Deterministic playback timing
- **Problem:** tying note scheduling to widget frames makes timing drift and hard to test.
- **Approach:** the scheduler is independent of any clock source and is driven by the player.
- **Outcome:** playback logic can be tested without a device or real time.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Draw Music system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    S[Stroke] --> Q[Quantiser] --> N[Notes]
    N --> SCH[Scheduler] --> R[Voice renderer]
    R --> SPK[Speaker]
    R --> WAV[WAV export]
    N --> MIDI[MIDI export]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod` |
| Audio | `flutter_soloud` with custom Dart synth voices |
| Storage | `sqflite` with migrations |
| Firebase | App Check, Remote Config, cloud data |
| Monetisation | In-app purchases and ad mediation |
| Sharing | `share_plus` |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
