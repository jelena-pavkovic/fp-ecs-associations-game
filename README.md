# Asocijacije — Functional Programming & ECS Engine

**[Play Live Demo](https://jelena-pavkovic.github.io/ime-repozitorijuma/)**

A browser-based word-matching game built with **Vanilla JavaScript** and **HTML5 Canvas**, demonstrating **Functional Programming** principles and a lightweight **Entity-Component-System (ECS)** architecture without external libraries.

## Architecture Highlights
- **Unidirectional Data Flow:** State updates run through a `pipe()` composition of pure functions (`inputSystem` -> `selectionAndPlacementSystem` -> `categoryCompletionSystem` -> `gameStatusSystem` -> `renderSystem`).
- **Immutability:** Every state transition returns a new state snapshot without mutating existing entities.
- **HiDPI Canvas Rendering:** Scales dynamically using `window.devicePixelRatio` for crisp typography and borders.

## Run Locally
Clone the repository and serve the directory using a local HTTP server (or open `index.html` directly if your browser allows local ES modules):

```bash
git clone [https://github.com/jelena-pavkovic/fp-ecs-associations-game.git](https://github.com/jelena-pavkovic/fp-ecs-associations-game.git)
cd fp-ecs-associations-game
python3 -m http.server 8000
```
