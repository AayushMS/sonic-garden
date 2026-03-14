# Sonic Garden

An interactive generative art experience where you plant musical seeds that grow into animated plants and play ambient sounds — cultivate a living, breathing audio-visual garden.

## Features

- 6 seed types: Chime, Moss, Petal, Bubble, and more — each with unique visuals and sound
- Click anywhere on the canvas to plant a seed at that spot
- Plants grow organically with procedural animation
- Each plant type generates its own ambient audio loop via Web Audio API
- Palette toolbar to switch between seed types
- Clear / reset tool to start a fresh garden
- Fully offline — no external audio assets needed

## Tech Stack

- Vanilla HTML / CSS / JavaScript
- Canvas 2D API for rendering
- Web Audio API for sound synthesis
- Google Fonts (Cormorant Garamond, DM Sans)
- No dependencies — single self-contained HTML file

## How to Run

Open `sonic-garden.html` in any modern browser. No build step needed.

```bash
open sonic-garden.html
# or serve locally if your browser blocks autoplay:
python3 -m http.server 8000  # then visit http://localhost:8000/sonic-garden.html
```

## Controls

| Action | Effect |
|---|---|
| Select a seed from the palette | Choose which plant type to place |
| Click on the canvas | Plant a seed at that location |
| Clear button | Remove all plants and reset |
