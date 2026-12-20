---
name: mainfx-bcc-lens-blur-dissolve
description: mainfx-bcc-lens-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Lens Blur Dissolve

Clean-room remake of BCC Lens Blur Dissolve (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_lens_blur_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **completion** - Transition Completion 0..100% (default 0); animate it from 0 to 100 to run the transition.
- **Iris Group:** `view_iris` false (true / false); `iris_shape` Circle (Circle / 3-16 Sides); `iris_sides` 6 (3..16); `curvature` 65 (0..100 percent); `iris_rotation` 0 (-180..180 degrees); `bokeh_shading` 35 (0..100 percent)
- **Noise Group:** `noise_intensity` 25 (0..100 percent); `noise_scale` 2 (0.25..8 x); `noise_stretch` 1 (0.25..8 x); `noise_blur` 25 (0..100 percent); `noise_seed` 0 (0..9999)
- **Highlights Group:** `boost_sup_mode` Luma Boost to White (RGB Max / RGB Glow / Luma Boost to White / Luma); `highlight_boost` 100 (0..400 percent); `highlight_threshold` 65 (0..100 percent); `suppress_threshold` 0 (0..100 percent); `boost_soften` 25 (0..100 percent)
- **The Animation Tuning Group:** `damage_ease_in` 0 (0..100 percent); `damage_ease_mid` 0 (0..100 percent); `damage_ease_out` 0 (0..100 percent); `dissolve_duration` 100 (0..100 percent)

## Presets

Six presets (`circle_clean`, `hex_bokeh`, `star_white`, `subtle_rack`, `view_iris`, `full`) cover circular, hexagonal, octagonal white, subtle Luma rack focus, the iris preview and the exact 100% endpoint.

## Clean-room notes

- Official docs list 27 controls and four groups but publish no kernel, bokeh construction, defaults, ranges or mode formulas. The 19-tap geometry, polygon radial function, darkening constants, noise coordinates, mode formulas, hump curve and defaults/ranges are clean-room choices.
- A true lens diaphragm has continuous diffraction; here the bokeh is a fixed 19-tap nearest-sampled kernel and may show discrete tap structure on tiny bright points.
- Defocus is approximated by a 5-tap cross blur of the mixed dissolve plus the 19-tap blurred highlight layer, not by physically accurate per-layer circle-of-confusion convolution. `Noise Blur` reduces noise contrast rather than running another blur pass.

## Fuel notes

Two rgba32f passes plus final shader (3 passes total, within the 8-pass limit). `lb_hi`: 8 nearest input channel reads plus 3-octave `fbm2` when noise intensity > 0. `lb_bokeh`: exactly 19 nearest pass taps x 3 channels (bounded; zero extra taps). Final: 5-position cross x 2 inputs x 4 channels = 40 nearest input channel reads, 3 bokeh pass reads, no loops. Endpoint guards skip all work. View Iris skips dissolve/bokeh math and only uses trigonometry.

See README.md for the full behavior formulas, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_blur_dissolve --effect-preset circle_clean --effect-params '{"completion":50}' --effect-input to=shot2.png`.
