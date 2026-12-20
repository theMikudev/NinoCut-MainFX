---
name: mainfx-bcc-lens-shape
description: mainfx-bcc-lens-shape usage notes for the NinoCut MainFX suite.
---

# BCC Lens Shape

Use `com.themikudev.mainfx.bcc_lens_shape` for image-defined lens bokeh: the optional `iris_shape` input supplies the highlight kernel to a compact 9-tap nearest filter.

- `--effect-input iris_shape=shape.png` (optional; map role). Channel: Luma, Alpha, RGB Independent, Red, Green, Blue. Without a map the effect uses a uniform circular 9-tap iris.
- Kernel shaping: `iris_scale` 0..100 px (default 12), `scale_x`/`scale_y` 0.1..4 oval scaling, `iris_threshold` 0..100 (default 50), `quality` Normal, Sharp, Sharper for edge softness 0.35/0.16/0.05. `iris_offset_x/y` -100..100 shift the map lookup; `iris_auto_center` (default false) adds a 5-point centroid probe.
- Highlights per tap: `highlight_boost` 0..400%, `highlight_threshold`, `boost_soften`, `gamma`, `boost_mode` (RGB Max, RGB Glow, Luma Boost to White, Luma), `suppress_threshold`.
- Depth of field: `z_mode` Off/On/View Focus Map/View Z Map/Mask Defocused Pixels; optional `--effect-input z_map=depth.png` or source channel fallback; `z_channel`, `z_smoothness`, `focal_point`, `depth_of_field`, `z_gamma`, `near_scale`/`far_scale`.
- Post: `apply_mode` (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Difference, Soft Light, Hard Light, Color Dodge, Color Burn), `apply_mix` 0..100, `mix_with_original` 0..100. `view_iris` previews the shape channel on black; `show_iris_widget` and `gpu_rendering` are host-only no-ops.
- Fuel: 9 nearest source taps + up to 9 channel-selected map probes; auto-center +5 probes; Z probe +4 or +20 reads; no bilinear. Early-outs on radius < 0.25, in-focus Z, Mix 100%, or zero total weight.
- Presets: circle_fallback, star_shape, oval_anamorphic, auto_center_glow, screen_bloom, soft_focus_mix, z_focus_circle, iris_preview.
