# Vanta website

The website for [Vanta](https://github.com/haisakie/pulse), served by GitHub Pages at https://vanta-gg.github.io/.

- `index.html`: the home page, self-contained (inline CSS and JS, self-hosted font). Download buttons point at the newest release that has the exe, and the "What's new" card reads that release live from GitHub. The recent-changes list under it is written by hand: add a line for each release worth mentioning.
- `img/shots/`: app screens at 2x (2560×1600, WebP): recreations of Vanta's v0.9.9 screens with sample data, drawn in HTML with the app's own fonts, colours and glass so they stay sharp on any screen. `tools/polish_shots.py` is the older route from the app's CI screenshots.
- `fps-calculator/`: the FPS calculator. It reads Vanta's own `hardware.json` from the app repo (falls back to `data/hardware.json`).
- `guides/`: FPS guides, built by `python tools/build_guides.py` (edit the content there, then run it).
- `stats.html`: live download counts and stars from GitHub, and a link to the GoatCounter visits dashboard.
- `guide/guide.json`: live data for the app's PC guide, refreshed nightly by `.github/workflows/refresh-guide.yml`.
