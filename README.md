# 🎵 Visualizer

> *Drop a song. Watch it explode.*

A full-screen audio visualizer built with the Web Audio API and Canvas. No libraries, no dependencies — pure browser technology. Four visual modes, beat detection, particle effects, and colors that react to your music in real time.

![Visualizer Screenshot](screenshot.png)

---

## ✨ Features

- **4 visual modes** — Radial (circular), Bars, Waveform, Spiral
- **Beat detection** — bass frequencies trigger particle bursts and pulse effects
- **Mouse reactive** — move your cursor to shift the color temperature and tilt the visuals
- **Drag & drop** — just drop any audio file onto the page
- **Progress bar** — click anywhere on the bottom edge to seek
- **Full keyboard support** — Space to play/pause, M to mute
- **Zero dependencies** — Web Audio API + Canvas 2D, nothing else

---

## 🚀 Getting started

```bash
git clone https://github.com/YOUR_USERNAME/visualizer.git
cd visualizer

# Just open it — no build step needed
open index.html
```

Or serve it locally (required for some browsers due to audio CORS):

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then open `http://localhost:8080` and drop a music file onto the page.

---

## 🎨 Visual modes

| Mode | Description |
|------|-------------|
| **Radial** | Frequency bars radiate outward from a central orb. The inner ring shows the raw waveform. |
| **Bars** | Classic vertical frequency bars with a reflection and glowing top dots. |
| **Wave** | A continuous waveform with a filled gradient area and a mirrored ghost below. |
| **Spiral** | Frequency data mapped along an Archimedean spiral that slowly rotates. |

---

## 📁 Project structure

```
visualizer/
├── index.html    # Everything — HTML, CSS, JS in one file
└── README.md
```

It's intentionally a single file. No build step, no npm, no bundler — just open and run.

---

## 🌐 Deploying

Since it's a static file, deploy anywhere:

- **GitHub Pages** — enable in Settings → Pages → Deploy from main branch
- **Netlify** — drag and drop the folder
- **Vercel** — `vercel` in the terminal

> Note: Some browsers block the Web Audio API on `file://` URLs. Use a local server or deploy to a host.

---

## 🔧 Customizing

Everything lives in `index.html`. Key things to tweak:

**Colors** — find the `freqColor()` function and adjust the HSL formula.

**FFT size** — change `let FFT = 2048` for more/less frequency detail (must be a power of 2).

**Smoothing** — `analyser.smoothingTimeConstant = 0.82` — higher = smoother, lower = more reactive.

**Beat threshold** — in the main loop, `if (beat > 0.65)` controls when particles fire.

---

## 📄 License

Copyright (c) 2026 Mariam Tsagareishvili. All rights reserved.

---

*Built with the Web Audio API and Canvas 2D. No libraries.*
