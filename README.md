# blackmask

Browser-based 2D pixel-art fighting game built with vanilla JavaScript and HTML5 Canvas (zero build step, no runtime dependencies).

## Play Online

**[Play on GitHub Pages](https://ferdinandoconte.github.io/blackmask/)**

> **Mobile tip:** play in landscape orientation for the best experience.

## Run Locally

Because the game loads sprite sheets and audio metadata via `fetch()`, serve the directory over HTTP rather than opening `index.html` via `file://`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
