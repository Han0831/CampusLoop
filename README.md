# CampusLoop — HCI Assignment 2 Interactive Alpha Demo

Interactive browser-based mobile UI demo for **CampusLoop** (Taylor's University Lakeside Campus second-hand move-out platform, **ITS 63504 / ITS 69904 Human Computer Interaction — Assignment 2**).

## Coded Browser-Standard APIs (Zero External Libraries)

- **WebGL 1.0 (OpenGL ES 2.0)** — Custom GLSL vertex & fragment shaders rendering rotatable, zoomable 3D models of the Study Desk (`110 × 60 × 75 cm`) and Desk Lamp (`22 × 22 × 50 cm`) against the Locker B12 interior wireframe (`42 × 45 × 55 cm`), dynamically flagging locker fit (`green`) vs. oversized campus meet-up (`red`).
- **Web Audio API** — Synthesised two-tone unlock chime (`540 Hz → 810 Hz`, fading over `350 ms`) via `AudioContext`, `OscillatorNode`, and `GainNode`.
- **Web Speech API** — Optional accessible voice prompts via `speechSynthesis` announcing locker unlock, pass errors, collection confirmation, and 3D item dimensions.

## Files

- `index.html` / `campusloop-api-demo.html` — Standalone, offline-ready single-file HTML/CSS/JS demo (identical copy as `index.html` for GitHub Pages).

## Running Locally

Open `index.html` (or `campusloop-api-demo.html`) directly in any modern browser—no build step or internet connection required.
