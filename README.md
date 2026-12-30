# Vidcrap — AI Video Editing Studio

A complete local-first AI video editing workspace powered by **FFmpeg**, **Whisper**, **HyperFrames**, **Remotion**, **`video-use`**, **`anidoodle`**, **`huashu-art-motion`**, **`vox-director`**, and **`brag`**.

---

## Installed Tools & Engines

### 1. `video-use` (`tools/video-use`)
<img src="docs/tools/video-use-banner.png" width="680" alt="video-use banner" />

Conversation-driven video editor: silence/filler cutting, 30ms audio crossfades, color grading, circular PiP, SFX mixing, and burned captions.

### 2. `anidoodle` (`tools/anidoodle`)
<img src="docs/tools/anidoodle-banner.jpg" width="680" alt="anidoodle artist table banner" />
<img src="docs/tools/anidoodle-styles.jpg" width="680" alt="anidoodle 32 styles" />

Pure-code hand-drawn illustrations, drawing timelapses, and synthesized music across 32 styles.

### 3. `huashu-art-motion` (`tools/huashu-art-motion`)
<img src="docs/tools/huashu-art-motion-hero.jpg" width="680" alt="huashu-art-motion hero" />

36 art styles and 9 explainer animation grammars for narrated films and motion graphics.

### 4. `vox-director` (`tools/vox-director`)
<img src="docs/tools/vox-director-hero.jpg" width="680" alt="Vox Director paper collage" />

Vox-style paper-collage explainer & ad director (torn-paper cut-outs, halftone textures, talking-head A-roll, voiceover, and captions).

### 5. `brag` (`tools/brag`)
<img src="docs/tools/brag-hero.png" width="680" alt="brag hero" />

Turns any project website or repo into a polished launch video powered by **HyperFrames** (plus lean `/brag-slim` mode).

### 6. `Manim` (`tools/video-use/skills/manim-video`)
<img src="docs/tools/manim-hero.png" width="680" alt="Manim Mathematical Animation Engine" />

Mathematical animation engine for equations, graph morphs, state machines, and technical explainers.

### Core CLI Stack
- **FFmpeg 8.1 & FFprobe** — Cutting, scaling, PiP compositing, `-14 LUFS` loudness normalization
- **Whisper** (`openai-whisper` + `whisper-cli`) — Word-level transcription (English, Hindi, Hinglish)
- **HyperFrames** (`hyperframes`) — HTML/CSS/GSAP motion graphics rendered deterministically via headless Chrome
- **Remotion** (`@remotion/cli`) — React-based programmatic video compositions
- **Additional CLIs:** `auto-editor` (silence removal), `scenedetect` (shot detection), `yt-dlp`

To clone the external engines into `tools/` on a fresh machine:

```bash
mkdir -p tools && cd tools
git clone https://github.com/browser-use/video-use
git clone https://github.com/alexgreensh/anidoodle
git clone https://github.com/alchaincyf/huashu-art-motion
git clone https://github.com/Alisa0808/vox-director
git clone https://github.com/latent-spaces/brag
```

---

## How to Use (Prompts for Your AI Editor)

Drop your raw video into `projects/<project-name>/my_video.mp4` and paste any prompt below.

### 1. Creator Signature Edit (50/50 Split-Hook + Warm Terracotta Cards + Black-Pill Captions)
> Edit `projects/<name>/my_video.mp4` into a snappy 9:16 vertical Reel:
> - **Hook (first 2.5s):** 50/50 split-screen — top half showing an animated UI/code card with a dark bottom vignette and bold white title, bottom half showing my facecam.
> - **Body:** Trim dead silences with 30ms audio crossfades. Use warm terracotta gradients (`#E28B5F → #7C2D12`) with floating cream macOS-style cards (`#FBF7F2`), animated cursor clicks, and a circular PiP of my facecam in the bottom-right. Switch to dark obsidian (`#0B0C10`) for contrast on payoff metrics.
> - **Captions:** Burn lowercase/sentence-case 2–3 word chunks in white Medium sans-serif inside compact solid-black rounded pills in the lower third.
> - **Audio:** Add subtle tactile click/whoosh SFX from `assets/` and normalize to `-14 LUFS`.

### 2. Fast Silence-Cut + Clean Captions Only
> Transcribe `projects/<name>/my_video.mp4` with Whisper, cut out all silences and retakes with 30ms audio fades, add subtle alternating zoom-ins (`1.0x ↔ 1.07x`) on cuts, normalize to `-14 LUFS`, and burn clean captions in the 9:16 safe zone.

### 3. YouTube 16:9 Long-Form Talking Head
> Edit `projects/<name>/video.mp4` for YouTube (16:9, 4K if source is 4K). Keep my facecam as the spine, transition smoothly into a circular corner PiP whenever showing diagrams, code spotlights, or B-roll from `assets/`, add sound effects on card entries, and normalize to `-14 LUFS`.

---

## Style Gallery (Image → Prompt)

Pick any visual style below and copy its prompt directly into your editing request.

### 1. Braun / Industrial Lab (`d01_braun_swiss_orange`)
<img src="docs/styles/d01_braun_swiss_orange.png" width="260" alt="Braun Swiss Orange Style" />

**Prompt:**
> Use the **`d01_braun_swiss_orange`** style: matte alabaster `#F3F4F7` engineering grid (`96px` major / `24px` minor), floating white ceramic cards (`#FFFFFF`), `#11151C` Inter 800 display type, JetBrains Mono code snippets, and `#FF5500` International Orange focal accents. No top pill badges or HUD clutter.

---

### 2. Vercel Architectural Blueprint (`d02_vercel_blueprint_cobalt`)
<img src="docs/styles/d02_vercel_blueprint_cobalt.png" width="260" alt="Vercel Blueprint Cobalt Style" />

**Prompt:**
> Use the **`d02_vercel_blueprint_cobalt`** style: crisp `#FAFAFA` canvas with `72px` hairlines and `#C8C8D0` intersection dots, clean node diagrams in white with `#0055FF` Cobalt hero nodes and `#059669` Emerald active states, animated packet flow, and `60–70%` open negative space.

---

### 3. Warm Editorial Paper (`d03_warm_editorial_paper`)
<img src="docs/styles/d03_warm_editorial_paper.png" width="260" alt="Warm Editorial Paper Style" />

**Prompt:**
> Use the **`d03_warm_editorial_paper`** style: warm cream drafting vellum (`#FBF8F3`) with a subtle `64px` sandstone grid, sculptural serif headlines (`#1C1917`), minimal `#FFFDF9` cards, and `#D94E28` Terracotta accents.

---

### 4. Frosted Ice Glass (`d04_frosted_ice_glass`)
<img src="docs/styles/d04_frosted_ice_glass.png" width="260" alt="Frosted Ice Glass Style" />

**Prompt:**
> Use the **`d04_frosted_ice_glass`** style: cool porcelain gradient (`#F8FBFF → #EAF1F8`) with a `48px` millimeter grid, translucent frosted glass bento cards (`backdrop-filter: blur(24px)` with `2px solid #FFFFFF` borders), and `#FF5A1F` / `#0284C7` metric callouts.

---

### 5. Neo-Brutalist Developer Zine (`d05_neo_brutalist_zine`)
<img src="docs/styles/d05_neo_brutalist_zine.png" width="260" alt="Neo-Brutalist Zine Style" />

**Prompt:**
> Use the **`d05_neo_brutalist_zine`** style: off-white dot-grid paper (`#F7F7F2`), bold `3.5px solid #111111` borders, hard `10px 10px 0px #111111` offset shadows, and high-contrast `#FFE600` yellow / `#A7F3D0` mint cards for punchy hooks.

---

### 6. CAD Cyanotype Whiteprint (`d06_cad_cyanotype_light`)
<img src="docs/styles/d06_cad_cyanotype_light.png" width="260" alt="CAD Cyanotype Style" />

**Prompt:**
> Use the **`d06_cad_cyanotype_light`** style: borderless pale-cyan `#F3F8FC` millimeter schematic grid (`80px` major / `16px` minor), crisp `#0C2338` Space Grotesk headings, and `#0284C7` / `#F59E0B` technical cutaway diagrams.

---

### 7. Quant / Benchmark Telemetry (`d07_emerald_quant_telemetry`)
<img src="docs/styles/d07_emerald_quant_telemetry.png" width="260" alt="Emerald Quant Telemetry Style" />

**Prompt:**
> Use the **`d07_emerald_quant_telemetry`** style: pearl-slate `#F8FAFC` coordinate grid, bold `#0F172A` single-metric hero numbers, and smooth `#059669` Emerald curves or minimal 2-bar latency comparisons.

---

### 8. Swiss Kinetic Limestone (`d08_swiss_kinetic_limestone`)
<img src="docs/styles/d08_swiss_kinetic_limestone.png" width="260" alt="Swiss Kinetic Limestone Style" />

**Prompt:**
> Use the **`d08_swiss_kinetic_limestone`** style: `#F2F2EE` gallery limestone `120px` modular grid, stacked grotesque typography (`#A3A39E` muted setup lines → `#111111` bold payoff line) punctuated by a `#E62E2D` Crimson Red focal dot.

---

### 9. Anidoodle — 32 Hand-Drawn Code Styles (`tools/anidoodle`)
<img src="docs/styles/anidoodle_32_styles.jpg" width="520" alt="Anidoodle 32 Hand-Drawn Styles" />

**Prompt:**
> Use **`anidoodle`** (`tools/anidoodle`) to render a pure-code hand-drawn illustration/timelapse overlay in **[pick style: Cyanotype blueprint / Chalkboard / Ink & line-wash / Cut-paper collage / Risograph / Marker comic]** synced to my narration.

---

### 10. Huashu Art Motion — 36 Art Styles & Explainer Grammars (`tools/huashu-art-motion`)
<img src="docs/styles/huashu_35_styles.jpg" width="520" alt="Huashu Art Motion 36 Styles" />

**Prompt:**
> Use **`huashu-art-motion`** (`tools/huashu-art-motion`) to build an artistic explainer segment in **[pick style: Van Gogh impasto / Monet water / Pixel 8-bit / Editorial paper]** with narrated pacing and smooth camera choreography.

---

### 11. Vox Director — Paper-Collage Explainer (`tools/vox-director`)
**Prompt:**
> Use **`vox-director`** (`tools/vox-director`) to turn this topic/talking-head into a Vox-style paper-collage explainer with torn-paper cut-outs, halftone textures, bold cut-out headlines, and burned captions.



## Claude Code Skills (`.claude/skills/`)

Ready-to-use video editing skills that Claude Code automatically picks up inside this repository:

- **`reel-edit`** — 9:16 vertical Reel/Short pipeline (50/50 split-hook, style cards, circular facecam PiP, black-pill captions, SFX, `-14 LUFS`).
- **`silence-cut`** — Whisper word-level transcription, silence/retake trimming with 30ms crossfades, alternating `1.0x ↔ 1.07x` zoom cuts, and safe-zone captions.
- **`style-frame`** — Design tokens for `d01`–`d08` plus `anidoodle`, `huashu-art-motion`, and `vox-director` engines.
- **`audio-master`** — Two-pass FFmpeg `-14 LUFS` loudness normalization, voice cleanup chain, and non-ducking SFX mixing.

---

## Folder Structure

```text
video/
├── .claude/skills/            # Repo-local Claude Code video editing skills
├── README.md                  # Prompts, style gallery, and setup guide
├── docs/styles/               # Visual style reference cards for quick selection
├── tools/                     # Installed AI video editing engines & agent skills
│   ├── video-use/             # Conversation-driven video editor (transcription, EDL, PiP, SFX)
│   ├── anidoodle/             # Pure-code hand-drawn illustrations & timelapses (32 styles)
│   ├── huashu-art-motion/     # Artistic motion graphics & explainer grammars (36 styles)
│   ├── vox-director/          # Vox-style paper-collage explainer & A-roll director
│   └── brag/                  # Launch video generator powered by HyperFrames
├── assets/                    # Curated style references, B-rolls, SFX, and prompt templates
└── projects/                  # Your video projects (raw footage + edit/ outputs)
    └── honey-token/           # Example project (9:16 vertical Reel with split-hook & captions)
```
