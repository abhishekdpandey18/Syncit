# Syncit — Automatic Song Captioning Studio

A 100% client-side, zero-backend HTML5/CSS3/vanilla JavaScript studio for word-by-word song captioning, live karaoke preview, and DaVinci Resolve / Premiere / CapCut exports (`.srt`, `.vtt`, `.ass`, transparent `.png`, and transparent alpha-channel `.webm`).

## Deploy to GitHub Pages in 3 Steps

1. **Push Files:** Upload `index.html`, `.nojekyll`, and `README.md` to the root of a new GitHub repository (on the `main` branch).
2. **Enable Pages:** Open your repository **Settings → Pages**.
3. **Select Source:** Under **Build and deployment**, set Source to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**. Your live site will be available at `https://<username>.github.io/<repo-name>/` within 1–2 minutes.

## Features
- **Step 1 (Source):** Paste YouTube, YouTube Music, or Spotify URLs (`noembed` + YouTube OEmbed fallback + LRCLIB) or drop local MP3/WAV/OGG/M4A/MP4 audio for offline Web Audio vocal-onset alignment or Web Speech capture.
- **Step 2 (Sync):** Word-by-word timing chips, draggable waveform word dividers, pause-aware line splitting, Tap-to-Sync (`Space`), FPS grid snapping, regex Find & Replace, and 1-click overlap auto-fix.
- **Step 3 (Style & Export):** 5 kinetic presets (`Karaoke Glow`, `Pill Highlight`, `Pop Scale`, `Typewriter`, `Broadcast Clean`), custom saved presets, Alpha Grid transparency preview, and `.SRT` / `.VTT` / `.ASS` / transparent `.PNG` & `.WebM` export.
