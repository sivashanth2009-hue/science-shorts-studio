# Science Shorts Studio — Free Android PWA

A no-paid-API, offline-first browser app that creates animated science explainer shorts locally. It is a practical mobile alternative to the supplied Seedance/Ark batch repository, not a free Seedance clone.

## Included features
- Topic-to-storyboard templates (3–8 scenes depending on duration)
- Custom narration text
- Procedural animated science visuals (cinematic, space, ocean, history, nature)
- On-screen captions and progress indicator
- Preview playback
- Browser text-to-speech narration (uses the phone/browser speech engine; voice availability varies)
- On-device MediaRecorder export (MP4 only where supported; otherwise WebM)
- Installable PWA shell and service-worker cache for offline use after first load
- No API key, paid service, account, external JavaScript library or cloud rendering

## Run on Android
PWA installation requires HTTPS or localhost. Easiest free hosting options include GitHub Pages or another static HTTPS host:
1. Upload the contents of this folder to a repository.
2. Enable GitHub Pages for the repository (Settings → Pages → deploy from branch).
3. Open the Pages URL in Chrome on Android.
4. Choose Chrome menu → Install app / Add to Home screen.
5. Load once while online; the app shell is then cached for offline use.

For local testing on a computer: `python -m http.server 8080`, then open `http://localhost:8080`.

## Export notes
The app records its animated canvas with the browser MediaRecorder API. Codec support differs by browser/device. The app chooses MP4/H.264 only if the browser reports support; otherwise it exports WebM. If MP4 is required and WebM is produced, convert locally with FFmpeg:

```bash
ffmpeg -i science-short.webm -c:v libx264 -pix_fmt yuv420p -movflags +faststart science-short.mp4
```

On Android, FFmpeg can be installed through a trusted Termux package source, or use a free local video editor that accepts WebM. Export runs in the foreground; do not lock the phone or leave the page during rendering.

## Honest limitations
- This is procedural vector animation, not generative photorealistic AI video. It will not reproduce Seedance quality.
- Narration uses the built-in browser speech engine for playback. It is not mixed into the exported video in this initial version; captions are rendered into the video.
- Offline app shell does not mean a full generative AI model is bundled. All visual rendering here is local vector drawing.
- Browser memory, battery, supported codecs and device performance limit maximum duration/resolution.
- No paid API dependencies are included. No unlimited free cloud AI inference is promised.

## Source repository audit and migration notes
The supplied `x2843218-art/AIGC-generate_science_vedio` project is a Seedance batch client:
- `generate_chapter.py` uses the Volcengine Ark SDK and requires `ARK_API_KEY`.
- Model/endpoint are hard-coded in the Python script; API availability and billing are controlled by the provider.
- Polling is repeated until completion; production code should add a maximum timeout and explicit terminal failure handling.
- A retry after task creation can potentially create duplicate billable jobs if task state is lost.
- README examples and scripts have inconsistent output-folder assumptions (`outputs/shots` vs `outputs/shots01` in the reviewed version), which can break merging.
- `merge_chapter.py` assumes a fixed set/count of shot files and FFmpeg availability.
- The original workflow is desktop/Python oriented and does not provide an Android PWA UI.

This package replaces the paid cloud-generation dependency with a self-contained PWA. It does not silently call Ark, Seedance, or any other paid provider.

## File structure
- `index.html` — mobile interface
- `app.js` — storyboard, canvas animation, speech and export
- `manifest.webmanifest` — install metadata
- `sw.js` — offline app-shell cache
- `icon.svg` — app icon
