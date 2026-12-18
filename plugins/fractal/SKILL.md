---
name: mainfx-fractal
description: mainfx-fractal usage notes for the NinoCut MainFX suite.
---

# Fractal

Use `com.themikudev.mainfx.fractal` to generate Mandelbrot and Julia fractals, animated fractal zooms, psychedelic backgrounds, matte shapes from Solid Color sets, or fractal textures blended over footage with Blending Mode.

Key controls:
- `set_choice`: Mandelbrot, Mandelbrot Inverse, Julia, Julia Inverse, Mandelbrot Over Julia, Mandelbrot Inverse over Julia. `center_x`/`center_y` are the view center for Mandelbrot (default [-0.5, 0]) or the Julia constant c for Julia/Over-Julia choices.
- `magnification` (-64..64, default 1; layer height spans 2.6/|mag| complex units, negative flips the plane), `rotation` degrees, `exponent` p=2..6 (2 is fastest), `escape_limit` 4..32 (default 24).
- `palette`: Lightness Gradient (9 black->hue->white ramps, hues 45 deg apart), Hue Wheel, Black And White, Solid Color (set interior filled with Hue), Custom Gradient (uses typed `palette_gradient`); `hue`, `cycle_steps`, `cycle_offset`.
- `edge_highlight`: white lines at color-band edges, only when `oversample_factor` = 1.
- `oversample_factor` 1..4 and `oversample_method`: Edge Detect-Fast-May Miss Pixels (center + 4 probes, full grid only on edges) or Brute Force-Slow-Every Pixel (always N x N).
- `overlay`: ghosts the opposite set at 30% with a white crosshair + black drop shadow at the controlling point.
- `transparency`: makes black pixels transparent; `blending_mode`: None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten.

Presets: `classic_mandelbrot`, `hue_wheel_julia`, `bw_inverse_transparent`, `solid_color_julia_screen`, `julia_overlay_ghost`, `over_julia_ghost`, `cubic_custom_gradient`, `brute_force_screen`, `edge_highlight_neon`.

Tips:
- Animate `magnification` slowly for zoom dives or `cycle_offset` 0 -> 1 for cycling palette colors; keep `escape_limit` 24-32 for crisp boundaries.
- Fuel caps: Escape Limit <= 32, Oversample Factor <= 4; Overlay roughly doubles cost and non-2 exponents use slower polar powers. Prefer `oversample_factor` 1-2 and Edge Detect on HD frames.
- Output is premultiplied RGBA8 at source dimensions (transparent when `transparency` is on).
