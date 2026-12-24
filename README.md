# BHAAG LALA

A Chrome Dino-inspired endless runner browser game built with pure static web technologies—featuring a custom runner face, scrolling **Kela Nagar → Noida** highway panorama, custom obstacles (**group of girls**, **cafes & restaurants**, **`SASURAL` house**, and flying **`UDTA TEER` arrows**), diamonds & crystals, power-ups, and an embedded **`Bhaag Laalaa`** looping soundtrack.

## Live Demo

Deployed via GitHub Pages:

- https://a4arslaan.github.io/Bhaag-Lala/

## Tech Stack

- **HTML5** & **Canvas 2D** for rendering and game loop
- **CSS3** + Tailwind runtime utility script (`gstatic.com`)
- **Vanilla JavaScript (ES6+)** for physics, spawning, combos, and state
- **Web Audio API** (synthesized SFX) + **HTML5 `Audio`** (embedded MP3 soundtrack)
- **`localStorage`** for persistent high scores
- No bundler, Node.js runtime, or build step required.

All required visual assets and audio are embedded directly inside `index.html` as data URIs (with `bhaag_laalaa.mp3` kept alongside as a standalone copy), so subpath hosting on GitHub Pages works cleanly out of the box.

## Controls

| Action | Keys / Input |
| --- | --- |
| Jump / Double-Jump Flip | `Space`, `↑`, `W`, tap canvas, or **Jump / 2x** button |
| Slide / Fast-Fall | `↓`, `S`, swipe down, or hold **Slide / Drop** button |
| Pause / Resume | `P` or `Esc` |
| Mute Music & SFX | `M` |
| Restart | `R` |

## Run Locally

Open `index.html` directly in any modern browser, or serve it with Python:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deployment

Automated deployment is configured via [`.github/workflows/pages.yml`](.github/workflows/pages.yml). Every push to `main` stages only the public static site files (`index.html`, `.nojekyll`, `bhaag_laalaa.mp3`) into `_site/` and publishes them to GitHub Pages.
