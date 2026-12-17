# ascii-portrait-fire-water

A browser-based visual experiment that transforms portraits into animated ASCII art, then brings the result to life with colour, motion, fire and flowing-water effects.

## Overview

This project reimagines a portrait as a dynamic ASCII composition. Instead of displaying a static image, it samples image brightness and renders the result with text characters on an animated canvas.

When music is loaded, the portrait cycles through a dramatic sequence: fragments move outward with fire-like effects, then return with luminous water-like motion before the composition reforms.

## Features

- **Photo to ASCII** — Turn a chosen image into a character-based portrait.
- **Live camera capture** — Take a photo directly from a supported device camera.
- **Fire & water motion** — Portrait fragments split and reassemble with visual effects.
- **Music-reactive sequence** — Load a local audio file and synchronize the visual cycle to its playback timeline.
- **Colour atmospheres** — Switch between Mono, Matrix, Amber, Ice and Rose themes.
- **Download studio** — Choose style, detail and output size before exporting.
- **Multiple exports** — Save as PNG or copy the portrait as text.
- **Remembered portrait** — The browser can retain the processed portrait and selected theme using local storage.

## Visual Modes

- **MONO** — clean white characters on a deep-black background.
- **MATRIX** — electric green.
- **AMBER** — warm golden light.
- **ICE** — cool cyan.
- **ROSE** — vivid pink.

## How to Run Locally

No package installation or build step is required for the current version.

1. Download or clone this repository.
2. Keep the project files together in the same folder.
3. Open the folder in a code editor.
4. Start a local development server (for example, VS Code Live Server).
5. Open the local URL in a modern browser.

```bash
git clone https://github.com/Karthikeyan00045/ascii-portrait-fire-water.git
cd ascii-portrait-fire-water
```

Then launch `index.html` with a local server.

**Why use a local server?** Camera access through `getUserMedia()` generally requires HTTPS or a trusted local origin such as `localhost`. If camera access is unavailable, use **Choose photo** instead.

## How to Use

1. Open the page.
2. Select **Choose photo** to load an image, or **Take photo** to use a supported camera.
3. Select **Add music** and choose an audio file from your device.
4. Press **Play** to start the music-linked visual sequence.
5. Open **Download** to adjust style, detail and size.
6. Export the result as a PNG or copy it as text.

*The music-linked animation follows a timed split / merge cycle based on audio playback position; it is not beat detection.*

## Project Structure

```text
ascii-portrait-fire-water/
│
├── index.html          # Page structure, canvas and controls
├── styles.css          # Layout, controls and responsive styling
├── wallpaper.js        # ASCII rendering, animation, camera, audio and export logic
├── portrait-data.js    # Optional preloaded portrait data
└── README.md           # Project documentation
```

## Built With

- **HTML5** — application structure and canvas elements.
- **CSS3** — responsive interface and visual styling.
- **Vanilla JavaScript** — rendering, animation, camera, audio and export interactions.
- **Canvas 2D API** — drawing the animated ASCII portrait.
- **MediaPipe Image Segmenter** — optional person segmentation, loaded on demand from a CDN.
- **Browser APIs** — File input, camera capture, audio playback, local storage, download and sharing where supported.

## Privacy Notes

- Photos and audio are selected from the user's device.
- The processed portrait and theme may be stored in the browser's local storage.
- Camera use requires browser permission.
- The optional MediaPipe segmentation model is fetched from external Google and jsDelivr hosting when needed.
- Avoid using sensitive photos on shared devices, and clear this site's browser storage if you want to remove locally retained portrait data.

## Roadmap

Ideas for future development:

- [ ] Beat detection using audio frequency analysis.
- [ ] More particle styles and transition presets.
- [ ] Additional ASCII palettes and typography controls.
- [ ] More export formats and share options.
- [ ] Performance tuning for high-resolution displays.

## Author

**Karthikeyan Govindraj**

Data Analyst · Power BI Developer · Creative Technology Enthusiast

- GitHub: [@Karthikeyan00045](https://github.com/Karthikeyan00045)

---

**LIVING ASCII PORTRAIT — FIRE & WATER**

Built with code. Brought to life with light.
