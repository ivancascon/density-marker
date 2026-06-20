# Density Marker — installable, offline PWA

Timeline annotations / cue & timecode marking for live shows. Runs entirely in the browser, stores logs locally, and works offline once installed.

## Files
- `index.html` — the app
- `manifest.json` — web-app manifest (name, icons, standalone window)
- `sw.js` — service worker (offline caching)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — app icons

**Keep all files in the same folder.** Offline support needs a service worker, and browsers only run service workers over `http(s)` — not from a `file://` page. So serve these files (any static host works); after the first online visit everything is cached and the app runs with no network.

## Option A — GitHub Pages (free hosting)
1. Create a repo (e.g. `density-marker`) and upload all the files in this folder to the repo root (or a `/docs` folder).
2. Repo **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, branch `main`, folder `/ (root)` (or `/docs`). Save.
3. Wait ~1 minute. Your app is at `https://<your-username>.github.io/<repo>/`.
4. Open that URL in Chrome → the install icon appears in the address bar (or ⋮ menu → **Install Density Marker…**). Install it; it now launches in its own window and works offline.

## Option B — Any static host
Drop the folder on Netlify (drag-and-drop), Vercel, Cloudflare Pages, an S3 bucket, your own server — anything that serves the files over https. Then install from Chrome as above.

## Option C — Test locally
From this folder:

```
npx serve .
# or:  python3 -m http.server 8000
```

Open the printed `http://localhost:…` URL in Chrome and install. (Service workers are allowed on `localhost`, so offline works here too.)

## Updating the app
When you replace `index.html`, bump the cache name in `sw.js` (e.g. `density-marker-v1` → `-v2`) so installed clients fetch the new version. Close and reopen the app once after deploying.

## Notes
- **Fonts:** the app loads Google Fonts; the service worker caches them on first online load so they're available offline afterward. If fonts are never cached, the app falls back to clean system fonts — it still works.
- **Pop-out video:** uses a real second window (`window.open`); allow pop-ups for the site. This is for putting the video full-screen on a second monitor while the timeline fills the other.
- **Data:** logs/collections are saved in the browser's local storage for this origin. Installing or visiting from a different URL/origin starts a fresh library. Use the JSON export to move logs between machines.
