---
name: mainfx-sapphire-glintrainbow
description: mainfx-sapphire-glintrainbow usage notes for the NinoCut MainFX suite.
---

# GlintRainbow

Use `com.themikudev.mainfx.sapphire_glintrainbow` (Sapphire 2027 GlintRainbow, clean-room remake) to add star-shaped rainbow glints on bright highlights; best on dark footage with a few bright spots. Same family kernel as `sapphire_glint`, but rays fan into a spectrum via channel-shifted radial sampling instead of per-channel ray sizes.

- Source: `threshold` (0..4, default 0.7), `threshold_add_color` (#000000), `threshold_blur` (0..1, default 0.0896; radius = 0.5 + 9*threshold_blur + 14*blur_glint px), `glint_from_alpha` (0..1, default 0).
- Rays: `size` (0..8, default 2; axis length = min(w,h)*0.045*size*axis_size), `size_x`/`size_y` (default 1), `size_diag1`/`size_diag2` (default 0.75, diag1 TL->BR, diag2 TR->BL), `brightness_x/y/diag1/diag2` (0..16, default 1), `swap_diagonals`.
- Rainbow: `shift_out` (-2..4, default 1; moves rays outwards by 0.5*shift_out*axis length, making a gap), `shift_red` (-4..4, default 0.3) and `shift_blue` (-4..4, default -0.3) scale red/blue radial distances by 1 + 0.45*shift (green centered between them); `hue_shift` (-2..2 revolutions, default 0) rotates the resulting color; `scale_colors` (default [1,1,1]).
- Composite: `brightness` (0..20, default 1; 0 passes the source through), `blur_glint` (0..1), `affect_alpha` (default 1), `glint_under_source` (default 0), `source_opacity` (default 1), `bg_brightness` (default 1), `opacity` Normal (default) / All Opaque / As Premult.
- Optional inputs: `--effect-input background=<png>` (combined behind the source, brightened by bg_brightness) and `--effect-input matte=<png>` (scales source highlights before glint generation: `matte_type` Luma default / Color / Alpha, `invert_matte`).
- Presets: `documented_defaults`, `wide_rainbow`, `compact_prism`, `crimson_blue_fan`, `ghost_gap`, `anamorphic_rainbow`, `soft_glints`, `alpha_rainbow`.
- Clean-room approximations: gather kernel and threshold ramp follow the MainFX Glint family; rainbow separation comes from per-channel radial tap distances (near 0.45, far 1.0 of axis length + shift_out gap). `expand_borders` and `show_size` are parity no-ops. Output premultiplied RGBA8, same dimensions. Cost: 3 passes, up to 63 bilinear scalar taps in the gather pass.
