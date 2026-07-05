# Wordled — install on your Android phone

## One-time setup (about 3 minutes)

1. Your repo `github.com/GaliDev/Wordled` already exists.
2. Upload all 6 files from this folder to the repo
   (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, README.md).
   On mobile/desktop web: "Add file" → "Upload files".
3. In the repo: **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save**.
4. Wait ~1 minute. Your game is live at:
   `https://galidev.github.io/Wordled/`

## Install on your phone

1. Open that URL in **Chrome** on your Android phone.
2. Tap the **⋮ menu → "Add to Home screen"** (or "Install app" if Chrome offers it).
3. Done — Wordled now has its own icon, opens fullscreen like a native app,
   works offline, and saves your progress between sessions.

## Updating the game later

Replace index.html in the repo and bump the cache name in sw.js
(`wordled-v1` → `wordled-v2`) so phones pick up the new version.
