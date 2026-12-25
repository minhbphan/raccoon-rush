# Raccoon Rush — Midnight Snack Run

A tiny endless runner built with vanilla HTML, CSS, JavaScript, and original local sprite assets. No build tools, external libraries, audio downloads, or server required.

## [Play online]([url](https://minhbphan.github.io/raccoon-rush/))

## Play locally

Open `index.html` in a modern browser. (For development, a local static server is also fine.) Keep the `assets/` folder next to `index.html`.

## Controls

- **Space** — start from the title screen, jump during a run, and the **only** key that restarts after game over
- **Up Arrow / W** — jump during a live run only
- **Down Arrow / S** — hold to crawl under swooping pigeons; duck in mid-air to dive back down faster
- **Touch** — use the Jump and Duck buttons below the game; hold Duck to crawl or dive faster in mid-air. Touch controls never restart after game over
- **Music / FX toggles** — mute or enable procedural background music and sound effects

The music and sound effects are synthesized in-browser with the Web Audio API; no music files or external audio services are used. Audio begins after the first user interaction because browsers restrict autoplay.

Collect food for bonus points. Food placement checks for a generous horizontal safety zone around every hazard so a collectible is not placed right beside a trash can or pigeon. Your best score is saved in the browser using `localStorage`.

## Publish with GitHub Pages

1. Upload `index.html`, `README.md`, and the complete `assets/` folder to the repository root.
2. Open **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. GitHub Pages will publish the updated game at the repository's public URL.

Every time you upload a new version to the `main` branch, Pages will publish the update automatically.

## Assets

- `assets/raccoon-run-0.png` through `raccoon-run-3.png`: four-frame Raccoon A running animation
- `assets/trash-can.svg`: illustrated classic galvanized metal trash can

## Customize

All gameplay and drawing logic is in `index.html`. Search for `drawRaccoon`, `drawBin`, `spawnObstacle`, `spawnFood`, and `scheduleMusic` to adjust the game.
