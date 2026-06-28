# QR Generator

A minimal, fully client-side QR code generator. Type any link or text and get a scannable code instantly — everything runs in the browser, nothing is ever uploaded.

**[▶ Live demo](https://genz000.github.io/QR-Generator/)** (enable GitHub Pages to activate)

## Features

- **Live preview** — the code regenerates as you type
- **Adjustable size** — 160–640 px, exported at full resolution (× device pixel ratio)
- **Custom colors** — pick the ink and paper for the code
- **Error correction** — `L / M / Q / H` segmented control
- **Download PNG** — crisp, transparent-free export
- **Offline & private** — no network calls, no tracking, no dependencies to install

## Design

A paper-toned, technical aesthetic: a dot-matrix display heading (rendered with a CSS dot grid clipped through the glyphs) that echoes the QR code's own module grid, monospace utility labels, and hairline crop-marked framing.

## Usage

Just open `index.html` in any modern browser — that's it. The file is fully self-contained (the QR library is inlined), so it works by double-clicking with no server and no internet.

## How it works

QR matrices are computed with [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator) and drawn onto a `<canvas>` with a custom renderer, which is what enables the color options and the high-resolution PNG export. The library source is included as `qrcode-generator.js`; a copy of it is inlined into `index.html` so the page has zero external dependencies.

## License

MIT
