---
name: mainfx-universe-bokeh-transition
description: mainfx-universe-bokeh-transition usage notes for the NinoCut MainFX suite.
---

# Bokeh Transition (Universe)

Use `com.themikudev.mainfx.universe_bokeh_transition` as a two-input Universe transition. Source is the outgoing clip A; the required image input `to` (`--effect-input to=<image>`) is the incoming clip B. Keyframe `mix` 0..100% (0 = pure source, 100 = pure `to`, both exact early-outs).

Key controls:
- `shape` (enum, default "Circle"): Highlight shape of the bokeh disc used over both clips. Polygons use n sides with circumradius 1; Star is a 5-point star with outer radius 1 and inner radius 0.45 ("Octogon" is spelled as in the documented Universe shape list).
- `blur_amount` (float, default 100): Peak bokeh blur strength. Local radius R = Blur Amount * 0.1 * sin(pi * progress) pixels, so the bokeh blur rises to the peak at mid-transition and falls again. 0 reduces the effect to a plain crossfade.
- `blur_angle` (float, default 0): Rotates the shaped bokeh footprint around each pixel; 0 = upright, positive = clockwise on screen.
- `highlight_boost` (float, default 60): Relative luminance weighting of bright taps: -100 flattens bright taps to 0.1x, 0 is neutral, +60 up to 2.5x, +100 up to 3.5x. Weights are normalized so uniform areas do not brighten.
- `bokeh_ratio` (float, default 50): Squeezes the bokeh shape: 50 = round, lower values stretch vertically (0 = tall 0.57 x 1.74), higher values stretch horizontally (100 = wide 1.74 x 0.57), area-preserving 2^(+/-0.8*q).

Presets: `peak_bokeh`, `star_shimmer`, `anamorphic_squeeze`, `vertical_soft`, `falling_soft`, `full`.

Peak bokeh radius is `Blur Amount * 0.1 * sin(pi * progress)` px; 13 nearest taps (1 center, 4 inner, 8 outer) per clip. Mix 0/100 exact; use `--effect-input to=<image>` and keyframe mix 0..100.

Approximations: - **Fuel:** single shader pass, no loops over pixels/passes and no aux buffers. Mid-transition costs 13 taps x 2 clips x 4 RGBA channels = 104 nearest reads (`filter=0`), plus shape/hash math; endpoints cost a single copy and zero extra taps. Blur Amount 0 or near-endpoint `R < 0.001` costs 8 nearest reads (one center sample per clip and channel).

See README.md for the full parameter table and clean-room notes.
