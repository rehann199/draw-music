# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[Domain]
    L2[Synth and export]
    L3[Storage]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Store And Ads]
    L3 --> X2[System]
```

## 2. Main flow

```mermaid
flowchart LR
    S[Stroke] --> Q[Quantiser] --> N[Notes]
    N --> SCH[Scheduler] --> R[Voice renderer]
    R --> SPK[Speaker]
    R --> WAV[WAV export]
    N --> MIDI[MIDI export]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | Canvas, sound wheel, templates, library |
| Domain | Quantiser, scales, playback scheduler |
| Synth and export | Pure-Dart voices, WAV and MIDI writers |
| Storage | SQLite with ordered migrations |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Cloud copy of drawings, Remote configuration, App Check |
| Store And Ads | Play Billing purchases, Ad mediation |
| System | Low-latency audio engine, Share sheet |
