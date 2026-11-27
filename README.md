# Prism Run

A rainbow rhythm runner that runs in the browser. Jump over spikes, bounce off pads and fly through ship sections across 18 levels, from Easy to Extreme Demon.

## Play

- **Jump:** Space, Up arrow, W, click or tap
- **Menu:** Esc
- **Mute all:** M
- **Toggle music:** N
- **Calm sparkles:** F

## Install as an app

Prism Run is a Progressive Web App (PWA). Once it is hosted over HTTPS (for example on GitHub Pages) you can install it and play offline:

- **Android / Chrome / Edge:** open the page, then choose **Install app** (or **Add to Home screen**) from the browser menu.
- **iPhone / iPad (Safari):** tap **Share**, then **Add to Home Screen**.

## Run locally

The game is a single HTML file with no build step. The service worker only runs over `http(s)`, so serve the folder rather than opening the file directly:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Project layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole game |
| `manifest.webmanifest` | PWA metadata (name, icons, display mode) |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | App icons (SVG source plus PNG renders) |

## Updating the game

When you change any cached file, bump `VERSION` in `sw.js` (for example `prism-run-v2`) so installed copies pick up the new version.
