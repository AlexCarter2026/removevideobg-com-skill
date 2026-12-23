# RemoveVideoBG (.com) Parameters & Preflight Reference

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Transparent GIF Palette** | `255 colors + 1 transparency index (stats_mode=single)` | Eliminates jagged dithering halos around moving edges |
| **GIF Frame Rate** | `12–15 fps (max 480–640 px wide)` | Keeps transparent stickers under 2.5 MB for Slack, Discord, and email |
| **Green-Screen Despill** | `Suppress 520–560 nm green edge bounce` | Removes lime tint on blonde hair, glasses, and white shirts |
| **Web Alpha Video** | `VP9 WebM (yuva420p) + Safari HEVC Alpha` | Full 8-bit smooth anti-aliased alpha (unlike 1-bit GIF transparency) |
| **NLE Studio Master** | `ProRes 4444 Straight Alpha` | Zero haloing in Premiere Pro, DaVinci Resolve, and CapCut |
| **Source Shutter Speed** | `1/60s–1/125s @ 30fps` | Crisp hand and hair boundaries for clean frame-by-frame matting |

## Delivery Profiles

| Profile | Primary Target | Format | Key Constraint | Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Transparent Reaction / Sticker GIF** | `480 px @ 15 fps` | GIF (palettegen + alpha) | 1-bit clean edge | <= 2.0 MB | Ready for Slack, Discord, Notion, and email newsletters. |
| **Green-Screen Spill Cleanup** | `1080p @ 30 fps` | WebM Alpha / ProRes 4444 | Edge despill + straight alpha | Zero green halo | Fixes uneven studio chroma key lighting automatically. |
| **E-Commerce Product Cutout** | `1080x1080 @ 30 fps` | Dual WebM + HEVC Alpha | Crisp silhouette | <= 5.0 MB | Drops seamlessly onto white or dark product pages. |

## Local Preflight Command
```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt,width,height,r_frame_rate,nb_frames -of default=noprint_wrappers=1 "$1"
```
