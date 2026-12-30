---
name: audio-master
description: Master video audio with FFmpeg using two-pass -14 LUFS loudness normalization, gentle high-pass/compression cleanup, 30ms splice crossfades, and ducked SFX mixing.
---

# Audio Master (FFmpeg)

Use this skill to clean up voice tracks, mix sound effects, and normalize loudness for YouTube, Reels, and Shorts.

## Target Levels
- **Integrated loudness:** `-14 LUFS`
- **True peak:** `-1.0 dBTP`
- **Loudness range (LRA):** `11 LU`
- **SFX level (clicks/whooshes):** `-18` to `-24 dB` under voice peaks

## Two-Pass Loudness Normalization

Pass 1 — measure input:
```bash
ffmpeg -i input.mp4 -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null -
```

Pass 2 — apply measured values (replace `measured_*` from Pass 1 output):
```bash
ffmpeg -i input.mp4 -c:v copy \
  -af "loudnorm=I=-14:TP=-1:LRA=11:measured_I=<I>:measured_TP=<TP>:measured_LRA=<LRA>:measured_thresh=<thresh>:offset=<offset>:linear=true" \
  -c:a aac -b:a 192k -ar 48000 output_mastered.mp4
```

## Quick Voice Cleanup Chain
Apply before `loudnorm` when raw mic audio has rumble or uneven dynamics:
```text
highpass=f=80,lowpass=f=14000,acompressor=threshold=-20dB:ratio=3:attack=10:release=120
```

## Mixing SFX at Specific Timestamps
Use `adelay` (in milliseconds) + `volume` + `amix=inputs=N:normalize=0` so SFX never attenuate the main voice track.
