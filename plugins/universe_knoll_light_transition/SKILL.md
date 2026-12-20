---
name: mainfx-universe-knoll-light-transition
description: mainfx-universe-knoll-light-transition usage notes for the NinoCut MainFX suite.
---

# Knoll Light Transition (Universe)

Use `com.themikudev.mainfx.universe_knoll_light_transition` as a two-input Universe transition. Source is the outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is the incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `lens_style` (enum, default "Botany Bay"): Lens flare archetype (colour palette, spike count, halo/ghost weights). The vendor offers 31 unique presets including Botany Bay, Quantum5 and Atria; that full list is unpublished, so these six clean-room flare styles approximate documented examples.
- `scale_min` (float, default 1): Minimum overall flare element scale (documented default 1, slider range 0..5). Scale is linearly interpolated from Scale Min at Mix 0 to Scale Max at Mix 100 without changing flare position.
- `scale_max` (float, default 1): Maximum overall flare element scale (documented default 1, slider range 0..5). Higher values enlarge flare elements like zooming a lens.
- `brightness_min` (float, default 0): Minimum flare brightness (linearly interpolated toward Brightness Max as Mix rises). A brightness of 0 is the documented special case that does not render.
- `brightness_max` (float, default 100): Maximum flare brightness. Clean-room controls push the flare centre toward white and bloom as brightness increases; 0 does not render.
- `brightness_ramp` (float, default 35): Shapes how much of the brightness range renders over the transition: gain = (1 - Ramp/100) * 2.2. Closer to 100% gives less brightness; keyframe lower values near the brightest point (research example keyframes 100% entry, 25% midpoint, 50% exit).
- `saturation` (float, default 100): Colour intensity of the glow interior: 100 is neutral, lower values desaturate the flare, higher values intensify it.
- `color` (color, default "#ffffff"): Light source colour; affects hue/saturation only. Neutral colours (white/gray/black) do not darken the flare and leave the lens style palette in charge; chromatic colours override the style palette in proportion to their chroma.
- `path_angle` (float, default 0): Angle of the transition path and linear wipe in degrees (Left to Right preset uses 0, research also shows -35).
- `path_width` (float, default 50): Approximates aperture weight: widens the flare streak and ring along the transition edge (clean-room spread factor 0.25..2.0x from Path Width 0..100).
- `wipe_feather` (float, default 10): Feathering of the Linear Wipe boundary: 0% = crisp anti-aliased edge, 100% = soft feathery edge (half-width = Wipe Feather/100 * 0.25 of the wipe span, minimum 1 px). Ignored by Dissolve.
- `transition` (enum, default "Linear Wipe"): Type of transition under the flare: Linear Wipe along Path Angle with Wipe Feather, or a straight Dissolve.
- `manual_path` (bool, default false): Overrides the automatic lens-preset path with the explicit Start Point and End Point positions.
- `start_point` (vec2, default [0.1,0.5]): Manual flare path start in normalized frame coordinates [x, y] (0..1); used when Manual In/Out Points is on.

Presets: `botany_bay`, `quantum5_left_to_right`, `atria_dissolve`, `diagonal_feather`, `manual_path_natural`, `wireframe_guide`, `full`.

Animated procedural lens flare over Linear Wipe (projection along Path Angle + Wipe Feather) or Dissolve. Flare travels linearly start->end (auto 0.45 extent along Path Angle, or manual normalized Start/End points), scale = mix(Scale Min,Scale Max,progress), brightness amount = mix(Brightness Min,Max,progress)/100 * sin(pi*progress) * (1-Brightness Ramp/100) * 2.2; brightness 0 or scale 0 renders no flare. Lens Style palette is overridden only by chromatic Color (neutral never darkens); Saturation scales chroma. Elements: core, bloom, halo ring, Path-Width-scaled streak, starburst spikes, 2 ghost discs. Blend Mode composites the flare; Wireframe Preview draws path/markers. Six clean-room lens styles approximate the documented 31-preset library (Botany Bay, Quantum5, Atria named in docs).

Approximations: - **Fuel:** single shader pass, no loops, passes, buffers, camera taps or sample kernels. It performs 4 nearest reads of `to` (RGBA) plus one implicit source read, one `sin`, two `hypot`/`atan2` groups, a handful of `exp`/`pow`/smoothstep calls and optional wireframe segment math. Endpoints cost one nearest copy; Scale 0 or brightness 0 skips the flare math.

See README.md for the full parameter table and clean-room notes.
