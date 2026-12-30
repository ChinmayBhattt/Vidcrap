---
name: silence-cut
description: Transcribe talking-head video with Whisper, remove silences and retakes with 30ms audio crossfades, add subtle alternating jump-cut zooms (1.0x ↔ 1.07x), normalize audio to -14 LUFS, and burn clean safe-zone captions.
---

# Silence Cut & Clean Captions

Use this skill for fast, clean talking-head edits without heavy motion graphics.

## Workflow

1. **Transcribe with word timestamps**
   ```bash
   whisper projects/<name>/my_video.mp4 --model medium --word_timestamps True --output_format json --output_dir projects/<name>/edit/transcripts
   ```
   Use `whisper-cli` if configured locally for faster Apple Silicon inference.

2. **Detect silence & generate EDL**
   - Use `auto-editor` or FFmpeg `silencedetect` as a first pass:
     ```bash
     ffmpeg -i projects/<name>/my_video.mp4 -af silencedetect=noise=-35dB:d=0.35 -f null -
     ```
   - Cross-check with Whisper word timestamps so clipped word tails are preserved (`60–100ms` padding around speech).
   - Drop obvious retakes/stutters based on repeated phrases in the transcript.

3. **Smooth splices**
   - Apply `30ms` audio fade-in/out or `acrossfade=d=0.03` on every cut boundary.
   - Alternate subtle zoom-in scaling (`1.0x` ↔ `1.07x`) across consecutive cuts to mask jump cuts naturally.

4. **Captions (safe-zone aware)**
   - **9:16 vertical:** keep captions inside the central safe zone (`bottom >= 300px` on `1080x1920`).
   - **16:9 landscape:** bottom margin `8–10%` of frame height.
   - Chunk into 2–4 words per line, high contrast, readable at mobile size.

5. **Normalize & export**
   - Normalize integrated loudness to `-14 LUFS` (`loudnorm=I=-14:TP=-1:LRA=11`).
   - Export H.264 (`-crf 18 -preset medium -pix_fmt yuv420p`) with `-movflags +faststart`.
