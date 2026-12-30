---
name: reel-edit
description: Edit raw talking-head footage into a punchy 9:16 vertical Reel/Short using Vidcrap's split-hook layout, style gallery cards, circular facecam PiP, black-pill captions, SFX, and -14 LUFS loudness normalization.
---

# Reel Edit (9:16 Vertical)

Use this skill when the user asks to turn raw footage in `projects/<name>/` into a 9:16 vertical Reel, YouTube Short, or TikTok.

## Inputs & Outputs
- **Input:** `projects/<name>/my_video.mp4` (raw talking-head footage)
- **Output:** `projects/<name>/edit/final_reel.mp4` (`1080x1920`, H.264, `yuv420p`, AAC `-14 LUFS`)

## Workflow

1. **Inspect source media**
   ```bash
   ffprobe -v error -show_entries stream=width,height,r_frame_rate,codec_name,duration -of default=noprint_wrappers=1 projects/<name>/my_video.mp4
   ```
2. **Transcribe with word-level timestamps** (English / Hindi / Hinglish)
   - Run Whisper (`whisper-cli` or `openai-whisper`) with word timestamps enabled.
   - Save transcript under `projects/<name>/edit/transcripts/` (gitignored).
3. **Cut dead air & retakes**
   - Remove silences longer than `0.35s` and false starts/retakes.
   - Apply `30ms` audio crossfades at every splice to prevent clicks/pops.
4. **Build the 50/50 split-hook (first 2.5s)**
   - **Top half (`1080x960`):** Animated UI/code/title card with subtle dark bottom vignette and bold white hook title.
   - **Bottom half (`1080x960`):** Centered facecam crop.
5. **Body composition**
   - Switch between full-frame facecam (with subtle `1.0x ↔ 1.07x` alternating cuts) and motion cards/B-roll.
   - When showing full-screen cards, overlay facecam as a circular PiP in the bottom-right inside the 9:16 safe zone.
   - Default palette: warm terracotta gradient (`#E28B5F → #7C2D12`) with cream cards (`#FBF7F2`), switching to obsidian (`#0B0C10`) for payoff metrics — or use a requested style from `.claude/skills/style-frame/SKILL.md`.
6. **Burn captions**
   - 2–3 word chunks synced to Whisper word timestamps.
   - White Medium sans-serif inside compact solid-black rounded pills positioned in the lower third safe zone (above platform UI overlays).
7. **Mix SFX & normalize audio**
   - Add subtle click/whoosh SFX on card transitions (`-18` to `-24 dB` relative to voice).
   - Run two-pass FFmpeg `loudnorm` targeting `-14 LUFS`, `-1.0 dBTP` true peak.
8. **Verify**
   - Spot-check frames from hook (`0.5s`), mid-body, PiP transition, and payoff, plus audio sync and clipping.
