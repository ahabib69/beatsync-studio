# BeatSync Studio

A local-first music video editor built with React, TypeScript and Vite.

## Features
- Import one audio track and multiple image/video assets.
- Analyze audio amplitude changes in-browser to detect rhythm accents.
- Generate a different randomized scene sequence and effect mix each time.
- Preview, seek, title overlay, 16:9 / 9:16 / 1:1 formats.
- Export a real-time recording with audio using MediaRecorder (MP4 when the browser supports it, otherwise WebM).

## Run
```bash
npm install
npm run dev
```

## Notes
Media is processed in the browser and is not uploaded to an application server. Browser recording format support varies; Chrome/Edge commonly exports WebM. This is beat-aware editing, not generative AI footage creation or automatic lyric transcription. Keep the tab open during export.
