# Raccoon Rush — Midnight Snack Run

A tiny endless runner built with vanilla HTML, CSS, and JavaScript. No build tools, libraries, image downloads, or server required.

## Play locally

Open `index.html` in a modern browser. (For development, a local static server is also fine.)

## Controls

- **Space / Up Arrow / W** — jump over trash cans
- **Down Arrow / S** — duck under swooping pigeons
- **Touch** — use the Jump and Duck buttons below the game

Collect food for bonus points. Your best score is saved in the browser using `localStorage`.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub, for example `raccoon-rush`.
2. Upload `index.html` and this `README.md` to the repository's root (not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish. GitHub will show the public URL in **Settings → Pages**, usually `https://YOUR-USERNAME.github.io/raccoon-rush/`.

Every time you upload a new version to the `main` branch, Pages will publish the update automatically.

## Customize

All art is drawn directly on the canvas in `index.html`. Search for `drawRaccoon`, `drawPigeon`, and `drawBin` to adjust the sprites. Game tuning is near `spawnObstacle`, `spawnFood`, and the `update` function.
