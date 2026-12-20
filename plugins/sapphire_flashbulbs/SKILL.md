---
name: mainfx-sapphire-flashbulbs
description: mainfx-sapphire-flashbulbs usage notes for the NinoCut MainFX suite.
---

# Flashbulbs

Use `com.themikudev.mainfx.sapphire_flashbulbs` (Sapphire 2027 Flashbulbs, clean-room remake) to add press-camera flashbulbs firing over the current layer. No `use_matte` switch: a connected `--effect-input matte=<png>` restricts flashes automatically (white = flashes, black = none; Luma or Alpha per `matte_use`, flip with `invert_matte`).

- Style: `flash_style` Classic (default, style 0), Soft, Star or Ring (clean-room profiles).
- Flash generation: `brightness` (0..50, default 5; 0 disables), `flashes` (int 0..8, default 2, per-frame upper limit), `flash_randomness` (0..1, default 0.5; 0 = always Flashes, 1 = random 0..Flashes count), `seed` (default 0.1), `vary_brightness` (0..1, default 0.2), `flip_vertically` (default false).
- Size/shape: `flash_size` (0..8, default 1; base radius = Flash Size * 6.5% of min(w,h)), `flash_size_rel` (vec2, default [1, 1]; per-axis squash/stretch), `flash_gamma` (0.1..10, default 1; lower = broader/harder, higher = softer).
- Trail: `hold_frames` (int 0..3, default 1; flash persists into the next Hold Frames frames, decay^age), `flash_decay_rate` (0..1, default 0.1; higher = longer trails; 0 = no trail). Animate with sequence frames; identical seed and frame reproduce identical flashes.
- Combine: `combine` Add (default), Screen, or Flashes Only (transparent flash layer); `bg_brightness` (0..10, default 1); `affect_alpha` (0..8, default 1; flash RGB max * affect_alpha combined into output alpha); `opacity` Normal (default) / All Opaque / As Premult. `show_flash_size` is an inert widget toggle.
- Presets: `documented_defaults`, `stadium_crowd`, `red_carpet`, `star_paparazzi`, `halo_ring_flashes`, `screen_wedding`, `flashes_only_overlay`, `long_trails`.
- Clean-room approximations: flashes are white procedural profiles placed by hash3 per frame; the original style menu, glare styles and flash generator are undocumented. Clean-room fuel caps: flashes <= 8, hold_frames <= 3 (worst case 32 flash evaluations per pixel; defaults <= 4). Output premultiplied RGBA8, same dimensions.
