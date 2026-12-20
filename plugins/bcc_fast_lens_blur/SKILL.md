---
name: mainfx-bcc-fast-lens-blur
description: mainfx-bcc-fast-lens-blur usage notes for the NinoCut MainFX suite.
---

# BCC Fast Lens Blur

Use `com.themikudev.mainfx.bcc_fast_lens_blur` for clean-room lens defocus with shaped bokeh highlights.

- `iris_shape`: Circle (default) or 3..16 Sides; `iris_curvature` -100..100 rounds (+) or sharpens (-) blades; `iris_rotation` -180..180; `scale_x`/`scale_y` 0.1..4 for oval/anamorphic bokeh.
- `iris_scale` 0..100 px (default 12) is the blur radius; 0 or in-focus Z pixels pass through with zero taps.
- `quality`: Normal, Sharp or Sharper; shifts energy from the center tap to the 8-tap ring. `bokeh` -100..100 fills (+) or hollows (-) the core; `bokeh_shading` 0..100 darkens the interior.
- Highlights (per tap): `highlight_boost` 0..400%, `highlight_threshold` 0..100%, `boost_soften`, `gamma`, `boost_mode` (RGB Max, RGB Glow, Luma Boost to White, Luma), `suppress_threshold` for shadow damping. Optional deterministic grain: `noise_intensity`, `noise_scale`, `noise_stretch`, `noise_seed`.
- Depth of field: `z_mode` Off/On/View Focus Map/View Z Map/Mask Defocused Pixels; optional `--effect-input z_map=depth.png` (falls back to source `z_channel` Luminance/Alpha/Red/Green/Blue); `z_invert`, `z_smoothness` 0..100 (5-tap depth cross), `focal_point`, `depth_of_field`, `z_gamma`, `near_scale`/`far_scale`.
- Diagnostics: `view_iris` renders the iris shape on black; Z Map views ignore `mix_with_original`.
- `blur_alpha` default true; off preserves source alpha and clamps RGB to it. `mix_with_original` 0..100. `gpu_rendering` is host-only no-op.
- Fuel: 9 nearest taps (filter 0), early-outs on tiny radius, in-focus Z, Mix 100%; Z probe adds 4-20 reads only when enabled; no bilinear taps. Presets: soft_circle, hex_bokeh, anamorphic_oval, ring_bokeh, iris_preview, z_focus_pull, noisy_bokeh.
