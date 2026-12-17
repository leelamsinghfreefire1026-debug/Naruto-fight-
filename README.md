# Naruto vs Itachi — 2D Anime Duel

A browser-based, 10-second 2D anime-inspired duel scene.

## Run it
1. Open `index.html` in a modern browser (Chrome works).
2. Use **Pause**, **Restart**, or the timeline slider to control the scene.
3. On Android, open the repository's `index.html` using a browser after downloading the repository ZIP.

## What's included
- Canvas-rendered original character-inspired artwork (no external image assets).
- A 10-second looping scene with a moonlit battlefield, movement, chakra effects, Sharingan-inspired glow, impact flash, and captions.
- Timeline scrubbing and playback controls.

## Notes
This is a fan-made animation concept, not an official Naruto production. The character visuals are stylized original drawings; official anime artwork has not been bundled.


## Publish a live browser version
A GitHub Actions workflow is included at `.github/workflows/deploy.yml`.
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open the **Actions** tab and wait for **Deploy animation to GitHub Pages** to finish.
4. Your site will be published at: https://leelamsinghfreefire1026-debug.github.io/Naruto-fight-/


## Rendering diagnostics
The animation now reports a visible on-screen message if the browser encounters a rendering error, rather than silently showing a blank canvas.
