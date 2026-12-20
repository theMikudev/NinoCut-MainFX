---
name: mainfx-sapphire-embossglass
description: mainfx-sapphire-embossglass usage notes for the NinoCut MainFX suite.
---

# EmbossGlass

Use `com.themikudev.mainfx.sapphire_embossglass` (Sapphire 2027 EmbossGlass, clean-room remake) to emboss footage with bump relief plus lens warping and prism-like spectral dispersion.

- **Lighting:** `light_dir` vec2 default [-0.5, 0.361] (X right, Y down, 0.35 elevation), `brightness` (0..10, default 1), `light_color` ([1,1,1] default).
- **Bumps:** default relief = source straight luminance; enable `use_bumps_input` + `--effect-input bumps=<image>` for external map. `bumps_scale` (-10..10, default 1), `bumps_threshold` (0..4, default 0), `bumps_smooth` (0..50 px cross Gaussian, default 0.1), `subpixel_smooth` (default true).
- **Highlights:** `hilight_brightness` (0..1, default 0.5), `hilight_size` (0.1..4, default 0.5; exponent = 8 / size).
- **Spectrum/Lens:** `warp_red` (-4..4, default 0.5) and `warp_blue` (-4..4, default 1) are per-end lens distortion multipliers; `steps` (3..100, default 5) is the number of spectral samples, **effective samples clamped to 3..12** for fuel (13..100 behave as 12). `distort_amount` (-10..10, default 1), `filter` (default true bilinear), `wrap_x`/`wrap_y` No/Tile/Reflect (default Reflect/Reflect).
- **Dispersion math:** spectral warp factor mixes Warp Red -> Warp Blue over Steps; triangular weights assign red output near Warp Red, green near midpoint, blue near Warp Blue; each channel is a weighted average of that channel over its band. Equal warps (within 0.0001), zero displacement or flat bumps trigger the single-sample no-dispersion early-out.
- **Matte / Opacity / Crop:** enable `use_matte` + `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px), `invert_matte`. `opacity` Normal (default), All Opaque, As Premult. `crop_top/bottom/left/right` (0..4096 px) output transparent black outside. `show_light_dir` is UI-only no-op.
- **Presets:** `default_emboss_glass`, `prism_wide`, `crystal_prism`, `rainbow_glass`, `gold_prism`, `bumps_map_spectrum` (needs bumps input), `matte_luma_glass` (needs matte input), `mono_lens_no_dispersion`.
- **Limits:** RGBA8 premultiplied, same dimensions. Clean-room spectral average (not physical wavelength rendering); manual wrap clamps bilinear at seams/borders. Fuel: 2 bump passes + shader, 4 slope taps, early-out 4 reads or spectral loop ≤12×4 reads, crop outside early-out; under SDK 1.8.0 fuel `min(2B, 200M + px*1024)`.
