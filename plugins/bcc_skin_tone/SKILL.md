---
name: mainfx-bcc-skin-tone
description: mainfx-bcc-skin-tone usage notes for the NinoCut MainFX suite.
---

# BCC+ Skin Tone

Effect id `com.themikudev.mainfx.bcc_skin_tone`. Use for colorization filters that enhance skin tones (warmth, healthy rose, golden or bronze looks) with optional graduated application.

- `view`: Output or Grad (diagnostic tint gradient layer over black) - static enum.
- `skin_tone` enum: Warm Peach (default, base #ffdbc7), Golden Honey (#ffd49e), Rose (#ffccd6), Olive (#f2e3b8), Bronze (#f0b88c), Porcelain (#fff2ed), Custom (white base for a full Color-picker tint).
- Color group: `color` (default #ffffff, multiplies the preset base tint), `opacity` 0..100% (default 45), `preserve_highlights` 0..100% (default 60), `exposure_compensation` -4..4 stops (default 0.2, adds back brightness loss).
- Grad group: `grad_enable` (false = full frame, true = gradient-limited), `type` (six directions/strips), `size` 0..100% (default 50 when grad enabled), `angle` -180..180 deg, corner pin `upper_left`/`upper_right`/`lower_right`/`lower_left`.
- `mix_with_original` 0..100% (0 = colorized, 100 = original). Optional `matte` input + `use_matte` (Output view only). `gpu_rendering` is a compatibility enum with no effect on f32 output.
- Presets: `warm_peach`, `golden_honey`, `soft_rose`, `olive_glow`, `bronze_sun`, `porcelain_light`, `custom_rose_grad`, `warm_skin_bottom`, `grad_preview`.
- Single pass, no taps unless matte is enabled; gradient/corner-pin math is skipped unless `grad_enable` is on; identity corners skip Newton. Base tints and formulas are clean-room approximations documented in README.md.
