---
name: style-frame
description: Apply Vidcrap's curated visual style gallery (d01–d08 design tokens, Anidoodle, Huashu Art Motion, Vox Director) consistently when generating HyperFrames or Remotion motion cards, diagrams, and overlays.
---

# Style Frame Tokens

Reference this skill whenever building HTML/CSS/GSAP (`hyperframes`), React (`remotion`), or artistic overlays so typography, grids, and accent colors match the repository's style gallery in `docs/styles/`.

## Design Styles (`d01`–`d08`)

| ID | Canvas | Grid | Primary Accent | Typography |
| :--- | :--- | :--- | :--- | :--- |
| `d01_braun_swiss_orange` | `#F3F4F7` matte alabaster | `96px` major / `24px` minor | `#FF5500` International Orange | Inter 800, JetBrains Mono |
| `d02_vercel_blueprint_cobalt` | `#FAFAFA` crisp white | `72px` hairlines + `#C8C8D0` dots | `#0055FF` Cobalt / `#059669` Emerald | Clean geometric sans |
| `d03_warm_editorial_paper` | `#FBF8F3` drafting vellum | `64px` sandstone | `#D94E28` Terracotta | Sculptural serif (`#1C1917`) |
| `d04_frosted_ice_glass` | `#F8FBFF → #EAF1F8` | `48px` millimeter | `#FF5A1F` / `#0284C7` | Clean sans + frosted glass (`blur(24px)`) |
| `d05_neo_brutalist_zine` | `#F7F7F2` dot-grid paper | Dot grid | `#FFE600` yellow / `#A7F3D0` mint | Bold, `3.5px #111` borders, `10px` hard shadow |
| `d06_cad_cyanotype_light` | `#F3F8FC` pale cyan | `80px` major / `16px` minor | `#0284C7` / `#F59E0B` | Space Grotesk (`#0C2338`) |
| `d07_emerald_quant_telemetry` | `#F8FAFC` pearl-slate | Coordinate grid | `#059669` Emerald | Bold single-metric `#0F172A` |
| `d08_swiss_kinetic_limestone` | `#F2F2EE` limestone | `120px` modular | `#E62E2D` Crimson focal dot | Stacked grotesque (`#A3A39E` → `#111111`) |

## Specialized Engines
- **`anidoodle` (`tools/anidoodle`)** — Hand-drawn code illustrations/timelapses (32 styles).
- **`huashu-art-motion` (`tools/huashu-art-motion`)** — Narrated painterly/artistic explainers (36 styles).
- **`vox-director` (`tools/vox-director`)** — Paper-collage explainers with torn-paper cut-outs and halftones.

## Rules
- Maintain generous negative space (50–70%) so cards stay legible on mobile.
- Keep `d01` free of top pill badges or HUD clutter.
- Check contrast ratios for captions and key metric callouts before rendering.
