# Liquid Glass Playground

Interactive WebGL refraction playground — configure every aspect of a liquid glass effect in real time.

**Live demo:** https://bkmashiro.github.io/liquid-glass-playground/

---

## Features

- **IOR slider** — Index of Refraction (1.0–2.5), controls how strongly light bends
- **Chromatic Aberration** — RGB channel separation (dispersion) like real glass
- **Thickness** — glass profile depth, affects bend magnitude at the center vs. edge
- **Distortion Strength** — scales the overall refraction displacement
- **Roughness** — adds micro-surface noise, softens edges
- **Tint + Opacity** — colored glass with adjustable alpha
- **Reflection** toggle + Fresnel-based strength slider
- **Caustics** — animated light-focusing pattern on and around the glass
- **Edge Highlight** — SDF-derived rim highlight with anisotropic lighting
- **Glass Shape** — Circle / Rectangle / Lens / Irregular Blob (per-object)
- **Multiple Glass Objects** — up to 3 independently draggable glass elements
- **Background Scenes** — Colorful Bokeh, Grid Pattern, Photo Upload, Animated Noise, Lorem Ipsum Text
- **Freeze Animation** toggle
- **Drag to move**, scroll wheel to resize, pinch to resize on mobile
- **Copy CSS** — generates a `backdrop-filter` approximation
- **Save PNG** — exports composite canvas
- **Share** — encodes all parameters into the URL hash
- **Mobile responsive** — sidebar collapses to bottom sheet

## Technical Details

- Pure WebGL (no libraries/frameworks/build step) — single `index.html`
- Background rendered to FBO, copied to glass WebGL context each frame
- Glass uses a full-screen quad SDF shader: refraction via Snell's law approximation, Schlick Fresnel, animated caustics, SDF edge rim
- Chromatic aberration: separate UV offsets per R/G/B channel
- Blob shape: FBM-distorted signed distance field with per-object seed

## Usage

Open `index.html` in any modern browser, or visit the GitHub Pages link above.

- **Drag** a glass object to reposition
- **Scroll** over a glass object to resize it
- **Sidebar** controls affect all glass objects globally
- **Shape** and **Size** are per-active-object (click an object in the list to select it)
