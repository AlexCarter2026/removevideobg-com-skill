# RemoveVideoBG (.com) Production Troubleshooting Matrix

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Jagged white or black stair-step halo on transparent GIFs** | GIF only supports 1-bit binary transparency (on/off), not partial anti-aliasing | Use palettegen=reserve_transparent=1 with alpha_threshold=128, or switch to VP9 WebM / Animated WebP for smooth feathered hair. |
| 2 | **Lime-green glow on shoulders after chroma keying** | Light bouncing off a green screen too close to the subject | Keep subject 6+ feet from the backdrop and apply edge despill before final matte export. |
| 3 | **15 MB bloated GIF failing Slack/Discord upload limits** | Exporting 1080p at 30 fps into GIF | Downscale stickers to 480 px wide at 12–15 fps for crisp sub-2 MB files. |
| 4 | **Black background box in Chrome when dropping WebM** | Missing -pix_fmt yuva420p or -auto-alt-ref 0 during VP9 encoding | Always verify pix_fmt=yuva420p and alpha_mode=1 via ffprobe. |
| 5 | **Flickering cutout around fast waving hands** | Slow 1/25s camera shutter causing heavy motion blur | Shoot at 1/60s–1/125s with clear contrast between foreground and background. |
| 6 | **Solid background flash on loop boundary** | Unaligned first/last frame or missing disposal method in GIF | Set -gifflags -offsetting and confirm consistent frame disposal across the loop. |

Reference: [RemoveVideoBG (.com) Methodology](https://removevideobg.com/methodology).
