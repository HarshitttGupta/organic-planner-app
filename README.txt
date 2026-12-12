# Organic Chemistry Planner — Installable PWA

## Files
- `index.html` — planner interface and checklist
- `manifest.webmanifest` — install metadata
- `sw.js` — offline cache
- `icons/` — app icons

## Install on Android
A PWA must be served from **HTTPS** (or localhost) for installation and offline support. Opening `index.html` directly from Downloads will show the planner, but will not enable PWA installation.

### Easiest route: GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository, e.g. `organic-planner`.
3. Upload all files and folders from this package (keep the folder structure).
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear (usually `https://YOUR-USERNAME.github.io/organic-planner/`).
7. Open that HTTPS URL in Chrome on Android.
8. Tap **Install app** if shown, or Chrome menu **⋮ → Install app / Add to Home screen**.

Once installed, it can open as a standalone app and the planner shell works offline after its first successful load. Checklist progress is stored locally on that device/browser.

## Editing
Change the daily schedule in `index.html`. If you update cached files after deployment, increment the cache name in `sw.js` (for example `organic-planner-cache-v2`) to force the new version to be cached.
