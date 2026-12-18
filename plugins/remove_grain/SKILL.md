---
name: mainfx-remove-grain
description: mainfx-remove-grain usage notes for the NinoCut MainFX suite.
---

Clean-room remake of After Effects Remove Grain (`com.themikudev.mainfx.remove_grain`): sample-estimated, edge-preserving 2-scale denoise on premultiplied RGBA.

- Tune in documented order: `noise_reduction` (0..2, default 1; 0 = spatial off) and `red/green/blue_noise_reduction` -> `passes` (1..4, default 2; 3 and 4 identical) -> `mode` (Multichannel/Single Channel) -> `chroma_suppression` (Multichannel only, 100 = grayscale) -> Fine Tuning (`texture` 0..100%, `noise_size_bias` -100..100, `clean_solid_areas` 0..100%) -> Unsharp Mask (`unsharp_amount`, `unsharp_threshold` levels, `unsharp_radius` px) -> Temporal Filtering (`temporal_filtering`, `temporal_amount`, `temporal_motion_sensitivity`) -> Sampling -> Viewing Mode.
- Spatial filter = 3x3 bilateral fine pass + stepped 3x3 coarse pass (range sigma 0.07, coarse step clamp(passes,1,3)); auto gain = clamp(0.25 + 18 * luminance noise RMS, 0.25, 1) from up to 4 sample squares (the first min(N,4) of `number_of_samples` 1..8).
- Chroma suppression scales chroma around Rec.709 luma; Texture mixes RGB back toward the source; Noise Size Bias picks fine vs coarse; Clean Solid Areas pulls flat pixels to the coarse result; Unsharp Mask uses the fine/coarse passes as its blur estimate.
- Temporal Filtering blends raw `previous_frame` / `next_frame` pixels (auto in sequence renders) with motion-adaptive weights; enable it and set `noise_reduction` to 0 for buzzing-noise footage (preset `temporal_buzz`).
- Matte = color-matching matte (`matching_color`, `matching_tolerance`, `matching_softness`, `match_color_using` RGB/Hue/Chroma, `invert_match`) combined with optional `mask` input (when `mask_layer = Mask Input`, `combine_match_and_mask` Screen/Multiply); `amount` 0..100% blends processed (0) to original (100) in white matte areas, black areas are always processed; `blur_mat` softens the matte. `viewing_mode` Preview (default) shows a 200x200 preview rect over the source; use `Final Output` for full processed renders; `Blending Matte` and `Noise Samples` are diagnostics.
- Inputs: optional `mask`, `previous_frame`, `next_frame` (`--effect-input name=path`). Presets: `light`, `standard`, `heavy`, `temporal_buzz`, `single_channel_mono`, `color_match_keep_reds`, `masked_review`, `samples_view`.
- Caps: 4 analysis sample squares (estimate), Number of Samples 1..8 (view draws up to 8), Passes capped at step 3 (4 identical to 3), `source_frame` and `mask_size_mode` accepted for parity only (single source frame; inputs sampled 1:1), no rgba32f output.
