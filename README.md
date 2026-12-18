# Zee Video Downloader (PWA)

Free, zero-budget Progressive Web App that converts videos **in the browser**
with FFmpeg WebAssembly. No server, no paid APIs, no database, no uploads —
the video never leaves the device.

**Urdu guide:** see [README-URDU.md](README-URDU.md) for step-by-step
beginner instructions (free hosting + Android install) in simple Roman Urdu.

## Features

- Upload your own video, or fetch an **authorized direct video-file URL**
  (`.mp4`, `.webm`, `.mov`, …). Watch-page links (YouTube, TikTok, Instagram,
  Facebook, etc.) are refused; no DRM/login/paywall bypass, no scraping.
- Convert to **MP4** (H.264/AAC) or **WebM** (VP8/Vorbis — chosen over VP9
  for much faster encoding on phones).
- Quality options (360p/480p/720p/1080p) only at or below the source
  resolution detected from video metadata. Never upscales.
- Real FFmpeg progress events, understandable errors, download button with
  file name/size, localStorage history with clear-all, dark mode.
- PWA: manifest, 192/512 + maskable icons, service worker (offline shell;
  FFmpeg engine cached after first load).

## Tech

Plain HTML/CSS/JS. FFmpeg WASM single-thread core from jsDelivr CDN, pinned:
`@ffmpeg/ffmpeg@0.12.15`, `@ffmpeg/util@0.12.2`, `@ffmpeg/core@0.12.10`.
Single-thread means no COOP/COEP headers are needed, so free static hosting
works as-is.

## Run locally

Any static server, e.g.:

```bash
cd zee-video-downloader-pwa
python3 -m http.server 8000
# open http://localhost:8000
```

(Service workers require HTTPS or localhost.)

## Deploy free

- **Netlify Drop:** https://app.netlify.com/drop — drag the folder in.
- **GitHub Pages:** push files to a public repo → Settings → Pages →
  branch `main`, root folder.

Full click-by-click steps are in README-URDU.md.

## Install on Android

Open the HTTPS link in Chrome → ⋮ menu → **Install app** /
**Add to Home screen**.

## Limits (honest list)

- First conversion downloads the FFmpeg engine (~31 MB); internet required
  the first time. Afterwards it is cached by the service worker (subject to
  device storage quota).
- Conversion uses device memory/CPU: under 100 MB recommended on phones,
  hard limit 500 MB. Large files may be slow or fail.
- Direct-URL fetch is subject to the source site's CORS policy; many sites
  block cross-site fetching and that cannot be bypassed. Upload instead.
- Only MP4/WebM output in this MVP. MOV/MKV/AVI input is accepted for
  conversion; metadata/preview may not work for every container in every
  browser (then only Original quality is offered).
