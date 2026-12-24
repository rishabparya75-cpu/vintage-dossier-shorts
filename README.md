# Vintage Dossier Shorts

Automated 9:16 (1080×1920, 30 fps) documentary YouTube Shorts pipeline built with **Remotion**, **edge-tts**, and **GitHub Actions**—designed to run entirely from a mobile phone.

## What It Does
1. Generates a tight 45–58 second documentary script in `src/data/episode.json`
2. Synthesizes voiceover and caption timings via `scripts/generate_voice.py` (`edge-tts`)
3. Renders a 2D + 2.5D "Vintage Dossier" Short (tilted evidence cards, crimson highlights, date stamps, bold captions) using Remotion
4. Exports `out/video.mp4` and `out/metadata.json` (titles, description, hashtags) as a downloadable GitHub Actions artifact

## Visual Style
- **Background:** Dark charcoal/sepia desk (`#14110F`)
- **Cards:** Aged paper (`#EFE6D5`) with subtle CSS 2.5D tilt & parallax zoom
- **Accents:** Crimson (`#B22222`) for highlights/underlines, muted gold (`#C8A24A`) for date stamps
- **Safe zone:** Keep key text and cards at least `180px` from top, `360px` from bottom, and `140px` from right edge

## Mobile Workflow
1. Open the repo in **AntiGem (Claude Code)** and ask it to write a new episode into `src/data/episode.json` and `out/metadata.json` following `CLAUDE.md`.
2. Open **GitHub Mobile** → **Actions** → **Render Short** → **Run workflow**.
3. Wait a few minutes for the green checkmark, download the `short-output` artifact `.zip`, and unzip it on your phone.
4. Review `video.mp4` for accuracy and pacing, then upload via **YouTube Studio** using the title and description from `metadata.json`.

## Project Structure
- `CLAUDE.md` — Channel rules, visual style, and script constraints for Claude Code
- `src/data/episode.json` — Current episode script and scene data
- `scripts/generate_voice.py` — Converts script text to `public/voice.mp3` + timings
- `.github/workflows/render.yml` — Cloud render workflow (Node 22, Python 3.12, Remotion)
- `out/` — Rendered `video.mp4` and `metadata.json` (uploaded as Actions artifact)
