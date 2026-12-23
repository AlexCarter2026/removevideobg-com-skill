# RemoveVideoBG (.com) Agent Skill (`removevideobg-com-skill`)

A production-grade Agent Skill, engineering parameter reference, and QA workflow for **automated video & animated GIF background removal, green-screen spill suppression, transparent GIF palette optimization, and alpha matte delivery** built around [RemoveVideoBG (.com)](https://removevideobg.com).

## Architecture & Workflow

```text
[Source Input] ──► [1. Preflight Audit] ──► [2. Profile & Constraint Selection]
                                                       │
                                                       ▼
[Verified Output] ◄── [4. Objective QA] ◄── [3. RemoveVideoBG (.com) Execution]
```

## Quick Installation

```bash
git clone https://github.com/AlexCarter2026/removevideobg-com-skill.git ~/.claude/skills/removevideobg-com-skill
```

## Core Production Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Transparent GIF Palette** | `255 colors + 1 transparency index (stats_mode=single)` | Eliminates jagged dithering halos around moving edges |
| **GIF Frame Rate** | `12–15 fps (max 480–640 px wide)` | Keeps transparent stickers under 2.5 MB for Slack, Discord, and email |
| **Green-Screen Despill** | `Suppress 520–560 nm green edge bounce` | Removes lime tint on blonde hair, glasses, and white shirts |
| **Web Alpha Video** | `VP9 WebM (yuva420p) + Safari HEVC Alpha` | Full 8-bit smooth anti-aliased alpha (unlike 1-bit GIF transparency) |
| **NLE Studio Master** | `ProRes 4444 Straight Alpha` | Zero haloing in Premiere Pro, DaVinci Resolve, and CapCut |
| **Source Shutter Speed** | `1/60s–1/125s @ 30fps` | Crisp hand and hair boundaries for clean frame-by-frame matting |

## Delivery Profile Matrix

| Profile | Primary Target | Format | Key Constraint | Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Transparent Reaction / Sticker GIF** | `480 px @ 15 fps` | GIF (palettegen + alpha) | 1-bit clean edge | <= 2.0 MB | Ready for Slack, Discord, Notion, and email newsletters. |
| **Green-Screen Spill Cleanup** | `1080p @ 30 fps` | WebM Alpha / ProRes 4444 | Edge despill + straight alpha | Zero green halo | Fixes uneven studio chroma key lighting automatically. |
| **E-Commerce Product Cutout** | `1080x1080 @ 30 fps` | Dual WebM + HEVC Alpha | Crisp silhouette | <= 5.0 MB | Drops seamlessly onto white or dark product pages. |

## Supported Formats
- **Primary Formats**: Transparent GIF (256-color palettegen + alpha), WebM (VP9 yuva420p), MOV (ProRes 4444 / HEVC Alpha), MP4 (solid chroma replacement)
- **Methodology**: [RemoveVideoBG (.com) Methodology](https://removevideobg.com/methodology)

## Links
- [RemoveVideoBG (.com)](https://removevideobg.com)
- [RemoveVideoBG Online Video & GIF Background Remover](https://removevideobg.com/delete-video-background)
- [Transparent GIF & Green Screen Video Remover](https://removevideobg.com/gif-background-remover)
- [Alex Carter](https://removevideobg.com/author/alex-carter)
