---
name: mainfx-bcc-photographic
description: mainfx-bcc-photographic usage notes for the NinoCut MainFX suite.
---

# BCC+ Photographic

Effect id `com.themikudev.mainfx.bcc_photographic`. Use for Wratten-style photographic gels: Color Conversion (80A/80B/85/85B), Light Balancing (81A/81B/82A/82B), Color Compensating (CC05R/CC10R/CC10Y/CC10C/CC10M/CC10G/CC10B), Photographic gels (8 Yellow, 12 Yellow, 25 Red, 47 Blue, 58 Green) and None.

- `view`: Output or Grad (diagnostic gel gradient layer over black) - static enum.
- Filter selection: `filter` enum (default "85 (Color Conversion)"), clean-room RGB transmission approximations. `color` (default #ffffff) multiplies the selected filter.
- Color group: `opacity` 0..100%, `preserve_highlights` 0..100%, `exposure_compensation` -4..4 stops (adds back filter brightness loss).
- Grad group: `grad_enable` (false = full-frame gel, true = gradient-limited), `nd_brightness` 0..4 stops, `type` (six directions/strips), `size` 0..100%, `angle` -180..180 deg, corner pin `upper_left`/`upper_right`/`lower_right`/`lower_left`, `mix_with_original` 0..100%.
- `gpu_rendering` is a compatibility enum with no effect on f32 output. Optional `matte` input + `use_matte` (Output view only).
- Presets: `wratten_85_warm`, `wratten_80a_cool`, `wratten_81a_skylight`, `cc10m_balance`, `red_25_contrast`, `blue_47_sky_grad`, `golden_81b_grad`, `custom_gel_diagonal`, `cc_teal_strip`, `grad_preview`.
- Single pass, no taps unless matte is enabled; gradient/corner-pin math is skipped unless `grad_enable` is on; identity corner pins skip Newton. Filter triples and formulas are clean-room approximations documented in README.md.
