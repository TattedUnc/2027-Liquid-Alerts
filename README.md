# 2027 Liquid Glass Alerts — Hosted Project

This is a static website package for GitHub Pages. It contains:
- `overlay.html` — the existing V8 Liquid Glass alert renderer, adapted to accept URL settings.
- `settings/index.html` — a small settings page that generates the OBS browser-source URL.

## Publish with GitHub Pages (no software installation)

1. Create a **public** GitHub repository named `2027-liquid-glass-alerts`.
2. Upload `overlay.html` and the `settings` folder to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for GitHub Pages to publish the site.
6. Open `https://YOUR-GITHUB-USERNAME.github.io/2027-liquid-glass-alerts/settings/`.
7. Generate and copy the OBS URL.
8. In OBS, add a Browser Source with that URL and dimensions 1920 × 1080.

## Streamer.bot
- Enable the WebSocket Server in Streamer.bot.
- Default host/port are `127.0.0.1` and `8080`.
- Keep Streamer.bot running on the same PC as OBS.
- This overlay listens for `General.Custom` events with `data.event === "stream-alert"` and reads the alert fields from `data.payload`.

## Important
This package is prepared for publishing; it is **not already hosted**. GitHub Pages must be enabled in your GitHub account to create the public HTTPS URL. No GitHub credentials or account access are included in this package.

TikTok events still need to be routed into Streamer.bot (for example through a verified TikFinity integration). This project does not bypass TikTok's event source or automatically connect TikOps.
