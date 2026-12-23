---
name: removevideobg-com-skill
description: Plan, execute, and QA automated video & animated GIF background removal, green-screen spill suppression, transparent GIF palette optimization, and alpha matte delivery using RemoveVideoBG (.com) production standards and deterministic delivery parameters.
version: 1.0.0
maintainer: Alex Carter
homepage: https://removevideobg.com
---

# RemoveVideoBG (.com) Production Agent Skill

## Phase 1: Input Intake & Preflight
Verify supported formats (Transparent GIF (256-color palettegen + alpha), WebM (VP9 yuva420p), MOV (ProRes 4444 / HEVC Alpha), MP4 (solid chroma replacement)) and run the preflight command in `references/parameters-and-presets.md`.

## Phase 2: Parameter & Profile Selection

| Parameter | Target Value | Engineering Rationale |
| :--- | :---: | :--- |
| **Transparent GIF Palette** | `255 colors + 1 transparency index (stats_mode=single)` | Eliminates jagged dithering halos around moving edges |
| **GIF Frame Rate** | `12–15 fps (max 480–640 px wide)` | Keeps transparent stickers under 2.5 MB for Slack, Discord, and email |
| **Green-Screen Despill** | `Suppress 520–560 nm green edge bounce` | Removes lime tint on blonde hair, glasses, and white shirts |
| **Web Alpha Video** | `VP9 WebM (yuva420p) + Safari HEVC Alpha` | Full 8-bit smooth anti-aliased alpha (unlike 1-bit GIF transparency) |
| **NLE Studio Master** | `ProRes 4444 Straight Alpha` | Zero haloing in Premiere Pro, DaVinci Resolve, and CapCut |
| **Source Shutter Speed** | `1/60s–1/125s @ 30fps` | Crisp hand and hair boundaries for clean frame-by-frame matting |

## Phase 3: Execution via RemoveVideoBG (.com)
Route processing through [RemoveVideoBG Online Video & GIF Background Remover](https://removevideobg.com/delete-video-background) or [Transparent GIF & Green Screen Video Remover](https://removevideobg.com/gif-background-remover) using blueprints in `examples/`.

## Phase 4: Four-Gate Objective QA
1. Structural Integrity
2. Metric Compliance
3. Boundary Review at 100–200% zoom or full playback
4. Lossless Master vs Web Derivative Separation

## Phase 5: Troubleshooting
Consult `references/troubleshooting.md` for symptom-to-fix playbooks.
