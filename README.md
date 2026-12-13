# Dot-Matrix-Image-Comparison

A browser-based **3D Drone Light Show & Dot-Matrix Portrait Generator** built in a single self-contained [index.html](index.html) using Three.js, custom WebGL shaders, and pure JavaScript computer vision. Upload any selfie or portrait photo, optionally type a name, preview the dot-matrix formation, and launch a 20-second animated night-sky drone show with fireworks and video/image export.

**Live Demo:** https://dot-matrix-image-comparison.vercel.app

---

## Features

- **100% Client-Side & Private** — All image processing, WebGL rendering, audio synthesis, and video recording run locally in your browser. Photos never leave your device.
- **Transparent Background Removal (`Remove bg`)** — Automatically isolates the person/subject using local in-browser MediaPipe SelfieSegmentation (with transparent PNG alpha support and geodesic border-flood fallback), removing cluttered backgrounds in both the dot matrix and the uploaded preview thumbnail.
- **Full-Image Default, Zoom & Drag-to-Pan** — Displays 100% of your uploaded photo by default with zero head or body clipping, plus a **Zoom** slider (`1.0x–3.0x`), pinch/wheel zoom, and direct drag-to-pan (left, right, up, down) inside the preview box.
- **Accurate Dot-Matrix Portrait Sampling** — Processes images at `280×280` square resolution with foreground auto-levels, exposure balancing for shaded faces, multi-scale local contrast + unsharp sharpening, and edge-aware dithering (`sampleGrid`) on a hexagonal grid.
- **Per-Dot Size, Brightness & Color Shading** — Each drone dot modulates its size, alpha, and color smoothly based on local luminance:
  - **Photo colors** (on by default): Preserves natural skin tones, hair highlights, flowers, and clothing colors.
  - **Classic Warm Drone Mode** (toggle off **Photo colors**): Renders in a balanced warm amber/peach/ivory drone palette.
- **Drone Density Presets** — Choose between **Big** (`3,400` drones), **Medium** (`5,400` drones), and **Fine** (`8,200` drones, default).
- **Two Modes (`✨ Portrait` & `🎂 Birthday Wish`)** — Keeps **Portrait** as the clean default mode, plus a **Birthday Wish** tab featuring a beating 3D volumetric drone Heart, rose-pink & gold multi-line birthday drone text with floating dot-hearts, glowing top birthday wish banner, heart-shaped fireworks, and a "Happy Birthday" celesta music-box melody.
- **20-Second 3D Drone Show & Fireworks Finale** — Animates drone takeoff with divergence-free flow turbulence, a rotating 3D Fibonacci sphere, smooth morphing into the portrait + name, and synchronized fireworks bursts and rings over a glowing city skyline.
- **Image & Video Export** — Capture PNG snapshots mid-show or at the end, and record the show to `.mp4` (or `.webm` fallback via `MediaRecorder`).
- **Optional Procedural Sound** — Built-in Web Audio API ambient pad and firework pop synthesizer (muted by default).

---

## Show Timeline

| Phase | Time (20s show) | Description |
| :--- | :--- | :--- |
| **Intro** | `0.0s – 1.5s` | Night sky, stars, and city skyline fade in with opening caption |
| **Takeoff** | `1.5s – 5.0s` | Drones launch upward into a swirling turbulent cloud |
| **3D Sphere** | `5.0s – 9.2s` | Swarm snaps into a rotating Fibonacci sphere, then loosens |
| **Portrait Morph** | `9.2s – 12.0s` | Drones morph smoothly into the dot-matrix face and name |
| **Fireworks Finale** | `11.4s – 20.0s` | Multi-color firework bursts, rotating rings, and warm lens flare |

---

## Controls & UI

- **Mode Tabs (`✨ Portrait` / `🎂 Birthday Wish`)** — **Portrait** is active by default; switch to **Birthday Wish** to customize the greeting, preset wish chips, and sweet message.
- **Photo Dropzone** — Click or drag & drop any image (`accept="image/*"`). Shows a live dot-matrix preview with the original thumbnail.
- **Your name** — Optional name (max 16 chars) placed below the portrait.
- **Darker / Brighter** — Adjusts gamma exposure and sampling threshold in real time.
- **Zoom (`1.0x – 3.0x`) & Drag-to-Pan** — Adjust zoom with the slider, pinch, or scroll wheel, and drag directly on the preview to position your photo (`Reset` snaps back to full image).
- **Dots (`Big` / `Medium` / `Fine`)** — Switches total drone count (`3400` / `5400` / `8200`).
- **Video (`720p HD` / `1080p Full HD`)** — Selects video export resolution (`1080p Full HD` by default).
- **Toggles:**
  - `Remove bg` — Removes the image background into a transparent cutout for both the preview thumbnail and dot formation.
  - `Focus face` — Enables automatic gentle face-centered square framing (uncheck for default full-width square crop).
  - `Photo colors` — Switches between faithful photo RGB colors and warm monochrome drone LEDs.
  - `Record video` — Captures the 3D show canvas into a downloadable video file.
  - `Sound` — Enables Web Audio ambient synth and firework pops.

---

## Running Locally

Because everything lives in a single file with Three.js loaded via CDN, you can run it directly in any modern browser:

1. Clone the repository:
   ```bash
   git clone https://github.com/jahangiralom99/Dot-Matrix-Image-Comparison.git
   cd Dot-Matrix-Image-Comparison
   ```
2. Open `index.html` directly in Chrome, Edge, Firefox, or Safari — or serve it with any static server:
   ```bash
   npx serve .
   ```

### Built-in Demo Mode

You can test the renderer immediately without uploading a photo using URL query parameters:

- `?demo` — Loads a procedural test face (`makeDemoFace`) in the preview UI.
- `?demo&t=15&dots=fine&name=SKY` — Jumps directly to `15s` in the show with `Fine` dots and the name `SKY`.

---

## Tech Stack

- **MediaPipe SelfieSegmentation** — Client-side person foreground/background segmentation (`@mediapipe/selfie_segmentation`)
- **Three.js (`r128`)** — WebGL `THREE.Points` particle rendering with custom GLSL vertex/fragment dot glow shaders
- **HTML5 Canvas 2D** — Face cropping, YCbCr skin estimation, geodesic foreground segmentation, local contrast enhancement, and hexagonal stipple sampling
- **Web Audio API** — Procedural ambient pad and firework sound effects
- **MediaRecorder API** — 60 fps canvas video capture (`.mp4` / `.webm`)
- **Vercel** — Static hosting & continuous deployment from `main`

---

<p align="center">
  Developed by <a href="https://github.com/jahangiralom99"><strong>Jahangir Alam</strong></a>
</p>
