---
name: mainfx-bcc-pixel-fixer
description: mainfx-bcc-pixel-fixer usage notes for the NinoCut MainFX suite.
---

# BCC Pixel Fixer

Use `com.themikudev.mainfx.bcc_pixel_fixer` to repair bad sensor pixels, hot pixels and small dust spots at up to 10 configurable points. Each enabled point replaces an elliptical patch (radius Size X/Y px with 25% feather) with the average of four nearest background samples just outside the patch. Alpha is preserved; pixels outside active spots and runs with no points enabled do zero sampling.

## Key parameters
- `use_shape_1_for_all` (default off): reuse Point 1's size for every enabled point.
- `blur_tuning` 0..100% (default 50): moves the four background fill taps up to 4 px farther outside the patch for a wider/softer background estimate.
- `lock_size_xy` (default on): links each point's Size Y to its Size X; turn off for separate elliptical radii.
- `point_i_enable` (point 1 default on; points 2-10 default off), `point_i` vec2 normalized 0..1 (clamped -0.5..1.5), `size_i_x` / `size_i_y` int 1..24 px (default 2). Point 1 defaults to [0.5,0.5]. Pushing size past 5-6 px can show an obvious patch, per the vendor docs.

## Presets
`center_hot_pixel`, `off_center_dust_spot`, `vertical_hot_line`, `dust_cluster`, `same_shape_all_points`, `wide_soft_spot`, `zero_blur_tight_patch`.

## Notes
- Single pass, max 5 taps per active spot hit (center + 4 nearest background RGB taps = 12 scalar fetches), no loops/passes/extra inputs/state. Point blocks are unrolled; overlapping points blend sequentially.
- Clean-room approximation: elliptical soft-edged patch instead of a hard box, four axial background taps instead of a full 2D blur, 25% feather, 1..24 px size cap and Blur Tuning mapping are clean-room choices. The hidden BCC algorithm and exact defaults are undocumented.
- Output is source-sized RGBA8, alpha preserved, premultiplied RGB fill.
