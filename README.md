# before-after-slider

**[▶ Live demo](https://gugliermoelx.github.io/before-after-slider/)**

A tiny, private **before/after photo comparison** tool that runs entirely in
your browser. Made for photographers who want to show off Lightroom presets
(or any edit) on Instagram: drop in the original and the edited version,
drag the divider, export a split-view PNG.


## Privacy

**Your photos never leave your device.** Everything — loading, comparing,
exporting — happens locally in the browser. There is no server, no upload,
no tracking, and the page makes zero external requests, so it works fully
offline.

## Features

- Drag & drop or click to load the **before** and **after** images.
- Interactive comparison slider (mouse and touch, via Pointer Events).
- Toggleable *Before/After* labels, drawn into the export too.
- ES/EN language toggle (defaults to Spanish).
- One-click PNG export of the split view at the current divider position:
  - **Instagram 1080×1350** (4:5, centre-cropped), or
  - **original aspect ratio** of the after image.
- Swap button, dark elegant UI, responsive down to phone width.
- Plain HTML/CSS/JS in a single file. No frameworks, no build step.

## Usage

Open `index.html` in any modern browser — that's it.

To publish it free with GitHub Pages: push this repo, then in
**Settings → Pages** choose *Deploy from a branch* → `main` / root.
Your tool will be live at `https://GugliermoElx.github.io/before-after-slider/`.

## How it works

Images are loaded with `URL.createObjectURL` and shown stacked; the before
image is clipped with CSS `clip-path` as you drag. Export redraws both
images onto a `<canvas>` with cover-crop maths, clips the before half at
the divider, stamps the labels, and downloads the result as PNG.

## License

MIT — see [LICENSE](LICENSE).

---

## Resumen en español

Herramienta web para crear comparativas **antes/después** de tus fotos,
ideal para enseñar presets de Lightroom en Instagram. Arrastras las dos
fotos, mueves el divisor y descargas un PNG partido (1080×1350 o proporción
original). Todo se procesa en tu navegador: **las fotos nunca se suben a
ningún servidor** y funciona sin conexión. Solo abre `index.html`, o
publícala gratis con GitHub Pages.
