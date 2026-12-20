# Music Visualizer

A real-time audio visualizer that runs entirely in your browser. Drop in a song and watch it come alive with 8 visual modes, 6 color themes, beat detection and particle effects.

No installation, no dependencies, no build step. It is a single `index.html` file.

## Features

- **8 visualization modes:** Radial, Bars, Wave, Spiral, Mirror, Rings, Orbit, Notes
- **6 color themes:** Aurora, Sunset, Ocean, Neon, Forest, Mono (your choice is remembered)
- **Beat detection** with pulse rings and particle bursts
- **Mouse interaction:** colors and center point react to your cursor, with a music-note cursor trail
- **Full player controls:** play/pause, restart, seek bar, volume, mute, loop, fullscreen
- **Auto-hiding UI** while music plays, so the visuals take over
- **Responsive layout** for desktop and mobile
- Supports MP3, WAV, OGG, FLAC and AAC (depending on your browser)

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
3. Drag and drop an audio file onto the page, or click **Browse files**.

Your audio never leaves your device. Everything is processed locally in the browser using the Web Audio API.

> An internet connection is only needed to load the Google Fonts (Space Grotesk / Space Mono). Without it, the visualizer still works with fallback fonts.

### Run online with GitHub Pages

1. Go to your repository **Settings -> Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
3. After a minute, your visualizer will be live at `https://<your-username>.github.io/<repo-name>/`.

## Controls

| Key | Action |
| --- | --- |
| `Space` | Play / Pause |
| `M` | Mute |
| `<-` / `->` | Previous / next mode |
| `1` - `8` | Jump to a specific mode |
| `T` | Cycle color theme |
| `L` | Toggle loop |
| `F` | Fullscreen |

You can also click anywhere on the progress bar at the bottom to seek.

## Tech

- Vanilla HTML, CSS and JavaScript
- Canvas 2D for rendering
- Web Audio API (`AnalyserNode`) for frequency and waveform data

## License

This project is **free to use and test**, but you may **not copy, modify, or redistribute it without permission**. See the [LICENSE](LICENSE) file for the full terms.

If you would like permission to use it beyond what the license allows, please get in touch through my GitHub profile.
