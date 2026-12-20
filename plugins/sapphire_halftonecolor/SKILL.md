---
name: mainfx-sapphire-halftonecolor
description: mainfx-sapphire-halftonecolor usage notes for the NinoCut MainFX suite.
---

# HalfToneColor

Use `com.themikudev.mainfx.sapphire_halftonecolor` for colored halftone dots (CMY inks on white or RGB light dots on black).

- `dots_color`: `CMY` (default, subtractive cyan/magenta/yellow dots on white) | `RGB` (additive red/green/blue dots on black).
- Shared grid: `dots_frequency` (default 50, 0..500 = cells across the short side), `dots_angle` (-360..360 deg), `dots_rel_width` (0.01..8, wider >1), `dots_sharpness` (0..100, default 4 hardens edges), `dots_shift` (vec2 frame fractions).
- Per-plate offsets in cell units: `shift_red` (default [0,0.5]), `shift_green` ([0,0]), `shift_blue` ([0,-0.5]). In CMY mode these are cyan/magenta/yellow; in RGB mode red/green/blue.
- `saturation` (-2..10, default 1) scales chroma before screening; 0 gives a monochrome screen. `dots_lighten` (-2..2) lightens the pattern (less CMY ink, more RGB light). `smooth_source` (0..100 frame fraction) pre-blurs with a 5-tap cross.
- `opacity`: `Normal` | `All Opaque` | `As Premult`. Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = effect, black = source; `mask_use` Luma|Alpha, `blur_mask` px sigma, `invert_mask`). Missing mask = effect everywhere.
- Presets: cmy_default, rgb_light_dots, fine_cmy, pop_rosette, soft_pastel, rgb_mono_screen.
- Limits: 2 passes (mask + shader), 3 analytic dot evaluations per pixel, optional 5-tap Smooth Source; clean-room approximation of Sapphire's undocumented colour screener.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_halftonecolor --effect-preset cmy_default`.
