# Asocijacije — Functional Programming & ECS Engine

A browser-based word-matching game built with **Vanilla JavaScript** and **HTML5 Canvas**, demonstrating **Functional Programming** principles and a lightweight **Entity-Component-System (ECS)** architecture without external libraries.

## Architecture Highlights
- **Unidirectional Data Flow:** State updates run through a `pipe()` composition of pure functions (`inputSystem` -> `selectionAndPlacementSystem` -> `categoryCompletionSystem` -> `gameStatusSystem` -> `renderSystem`).
- **Immutability:** Every state transition returns a new state snapshot without mutating existing entities.
- **HiDPI Canvas Rendering:** Scales dynamically using `window.devicePixelRatio` for crisp typography and borders.

## Run Locally
Open `index.html` in any modern web browser.
