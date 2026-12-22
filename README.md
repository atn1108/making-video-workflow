# making-video workflow bundle

Bundled workflow folders for the making video project (crawl/reup + VoiceStudio/Muse).

## What's inside the ZIP
- mvtool.py, mv_config.json, mv_state.json — TikTok/Douyin crawl-download-prepare-dub/assemble-post pipeline (webapp :8765 + rowser-use + Edge debug).
- oice-app/ — VoiceStudio local app (TTS + render pipeline, port 8771).
- AI-auto-generate-video/, html-video/, srt-whiteboard-animation/, ppt-master/, ots/, 	mp/, data/ — supporting workflow folders/scripts.
- Planning/notes: MUSE-PLAN.md, KNOWLEDGE.md, DELIVERY-REPORT.md, etc.

## Excluded from ZIP

ode_modules/, __pycache__/, dist/, uild/, .git/, pilot/ (big deliverables), oice-app/outputs|thumbs|dist|build, and media/binaries (*.mp3 *.mp4 *.webm *.mkv *.mov *.zip *.exe *.part).

## Notes
- Flow 1 (crawl/reup) depends on local webapp 127.0.0.1:8765, fmpeg/ffprobe, rowser-use + Edge debug 9222, and helper scripts under 	mp/ (some generated per run).
- Flow 2A (VoiceStudio render) depends on fmpeg/ffprobe/node and demo-caption/{srt-to-ass,render-html}.mjs engine (must be present beside project root).
- Flow 2B (Muse creative) depends on local Muse/relay services (8095/8096) per MUSE-PLAN.md.
