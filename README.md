# Daniel Idoko — UI/UX & Engineering Portfolio

Personal portfolio for **Daniel Idoko** (`daniidoko`), designed around clarity, honest work-in-progress tracking, and zero-dependency static delivery.

> **"Make it clear. Make it work."**

## Structure

- `index.html` — Complete self-contained portfolio (semantic HTML, CSS custom properties, inline SVG artwork, accessible vanilla JS, and FOUC-free theme persistence).
- `assets/` *(optional)* — Drop in `daniel-portrait.jpg` and `daniel-avatar.jpg` to replace the built-in studio monogram fallbacks automatically.

## Features

- **Dual Theme System**: Light (*Studio Paper*) and Dark (*Obsidian Studio*) palettes persisted under `di-theme` in `localStorage` with `prefers-color-scheme` detection before first paint.
- **UI/UX Case Studies**: Interactive spec tabs (`Overview`, `UX Flow`, `System Spec`) on featured work and a filterable backlog of parked explorations.
- **Design Process Inspector**: Interactive 4-stage UI/UX workflow from discovery through engineering verification.
- **Zero External Dependencies**: No CDN fonts, no frameworks, no build step—loads offline and deploys directly to GitHub Pages.

## Local Preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Links

- **GitHub**: [github.com/daniidoko](https://github.com/daniidoko)
- **Repository**: [github.com/daniidoko/Portfolio-idoko](https://github.com/daniidoko/Portfolio-idoko)
- **LinkedIn**: [linkedin.com/in/daniel-idoko-673663455](https://www.linkedin.com/in/daniel-idoko-673663455/)
