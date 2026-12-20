---
name: mainfx-sapphire-dissolveflashbulbs
description: mainfx-sapphire-dissolveflashbulbs usage notes for the NinoCut MainFX suite.
---

# DissolveFlashbulbs

Use `com.themikudev.mainfx.sapphire_dissolveflashbulbs` for a dissolve punctuated by animated flashbulbs. Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact early-outs return source at 0 and `to` at 1. `transition_dir` reverses; `auto_trans=true` ramps by sequence frame. `dissolve_speed` 1..10 (default 3) accelerates the clip mix; flash activity still `sin(pi*p)`.
- Flashes: `flash_style` Classic|Star 4|Star 6|Star 8|Halo Ring|Soft Orb|Cross|Sparkle|Diamond|Twin Cross|Burst Dots|Comet; `max_flashes` 0..32 (default 20); `flash_randomness`, `flash_size` (0.4), `flash_rel_height`, `vary_brightness`, `seed`, `flip_vertically`.
- Trail/Tone: `hold_frames` 0..2 (default 1), `flash_decay_rate` (0.1), `brightness` (3), `flash_gamma` (1). Output: `combine` Add|Screen, `affect_alpha`, `opacity` Normal|All Opaque|As Premult.
- Presets: start, quarter_paparazzi, half_defaults, half_screen_star8, half_stadium, half_red_carpet, three_quarter_ring, reverse_half, full.
- Limits: single pass; grid cols x rows <= Max Flashes; only 3x3 cells per pixel; hold ages <=3 (0..2); 2 hash2 per cell-age; Hold Frames bounded 0..2; radius capped to cell so 3x3 search stays exact. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveflashbulbs --effect-preset half_stadium --effect-input to=shot2.png`.
