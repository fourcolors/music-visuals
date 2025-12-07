# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
npm install          # Install dependencies (serve, live-server)
npm start            # Serve on http://localhost:3000 (static)
npm run dev          # Serve with live-reload on http://localhost:3000
```

## Architecture

This is a single-file WebGL application (`index.html`) that renders GPU-accelerated fractal visualizations with audio reactivity.

### Key Components (all in index.html)

**Rendering Pipeline:**
- p5.js (v1.7.0) provides WebGL context and shader management
- Fragment shader computes fractals per-pixel (Mandelbrot, Julia, Burning Ship, Tricorn)
- Smooth iteration coloring with continuous potential algorithm

**Audio System:**
- Web Audio API for microphone input or audio file playback
- FFT analysis splits frequency data into bass/mid/treble bands
- Demo mode generates synthetic audio patterns when no input

**Fractal Navigation:**
- `ZOOM_LOCATIONS` array defines preset coordinates on fractal boundaries
- Infinite zoom uses boundary-following spiral to avoid solid black interior
- Audio modulates zoom speed (bass), rotation (mid), and color cycling (treble)

### Important Constraints

- Microphone requires localhost or HTTPS (Web Audio API security requirement)
- Zoom precision limited to ~10^14 (JavaScript float64), auto-resets at depth 180
- Shader iteration loop hardcoded to 800 max (GLSL requires compile-time constants)
