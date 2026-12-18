---
name: mainfx-universe-gradient-ramp
description: mainfx-universe-gradient-ramp usage notes for the NinoCut MainFX suite.
---

# Gradient Ramp

Use `com.themikudev.mainfx.universe_gradient_ramp` (Universe Gradient Ramp) to generate two- or three-color linear/radial gradients, moving glows, panel wipes, or gradient fills inside a layer's alpha.

Key controls:
- `start_point` / `end_point` (normalized vec2 0..1): ramp origin and far edge. Linear runs Start -> End; Radial is centered on Start with radius = Start-to-End distance. Keyframe both together to move a glow, or animate End alone for a growing/shrinking wipe.
- `ramp_shape`: Linear | Radial. `ramp_color`: Two Color | Three Color (enables `middle_color` / `middle_alpha` at the ramp center).
- `start_color`/`middle_color`/`end_color` and `start_alpha`/`middle_alpha`/`end_alpha` (0..100%; ~9% end alpha gives a classic outer glow). `reverse_colors` swaps Start/End colors.
- `interpolation`: Linear (wide linear blend) | Smooth (smoothstep, blend concentrated in the middle).
- `falloff` -100..100 shifts the blend boundary toward End (+) or Start (-); 0 is neutral.
- `radial_spread` 0..1 (Radial only): width of the outer blending zone; 0 = Start Color fills the whole radial, 1 = full center-to-edge ramp (default 0.5).
- `noise` 0..500: static deterministic grain added to RGB to mask banding (500 = about +/-0.1).
- `blend_mode`: Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light. `preserve_alpha` (default on) keeps the output alpha equal to source alpha and confines the gradient to it; turn off to fill transparent areas like a full-frame generator.

Presets: `black_white_linear`, `warm_three_color`, `radial_outer_glow`, `radial_neon_burst`, `diagonal_screen_sweep`, `horizontal_wipe_panel`, `reversed_falloff_overlay`, `full_frame_fill_no_preserve`, `soft_radial_multiply`.

Tips:
- For outer glows use Radial, Start at the glow center, End at center + desired radius, End Alpha 9-15%, and Screen or Add blend.
- For a transparent gradient-fill on text/mattes keep Preserve Alpha on; for a comp-filling backdrop turn it off.
- Falloff and Interpolation are not animatable in the manifest; animate points and colors for motion. Output is RGBA8 premultiplied at source dimensions with no loops or extra passes.
