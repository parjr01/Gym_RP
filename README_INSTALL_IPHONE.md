# IronLog — iPhone App Package (Ratnesh)

This ZIP contains everything needed to host **IronLog** for free on GitHub Pages and install it as a full-screen **iPhone app** (with custom icon, offline caching, free GitHub Gist sync, and Apple Health step import).

## Files Included
- `index.html` — Full IronLog app (4-Week Comeback Cut Plan, 100+ Veg/Street/Fast Food Diet Tracker, + Kcal, Medals, Always-On Lock-Screen HUD, Free GitHub Gist Sync & Apple Health Step Import)
- `manifest.json` — App metadata (Name: IronLog, Hevy Blue `#1F8BFF`, Fullscreen portrait)
- `sw.js` — Offline caching service worker
- `icon-192.png` & `icon-512.png` — Custom electric-blue barbell app icons

## Host & Install on iPhone (2 Minutes, 100% Free)
1. Create a public GitHub repository (e.g. `ironlog`).
2. Upload **all 5 files** inside this ZIP and commit.
3. Go to **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. Open `https://YOUR-USERNAME.github.io/ironlog/` in **Safari** on your iPhone.
5. Tap **Share → Add to Home Screen → Add**.

## Bonus: Pull Steps from Apple Health Automatically
1. Open the **Shortcuts** app on your iPhone → **+**.
2. Add **Find Health Samples** (`Steps`, Start Date `is Today`) → **Calculate Statistics** (`Sum`).
3. Add **Open URL** with `https://YOUR-USERNAME.github.io/ironlog/?steps=[Sum]`.
