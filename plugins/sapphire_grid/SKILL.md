---
name: mainfx-sapphire-grid
description: mainfx-sapphire-grid usage notes for the NinoCut MainFX suite.
---

# Grid

Clean-room NinoCut v3 remake of the Boris FX Sapphire 2027 **Grid** effect: a perspective line grid on a flat 3D plane composited over the source layer.

Use `com.themikudev.mainfx.sapphire_grid` when you need a retro/technical perspective grid, blueprint overlay, synthwave floor or 3D lattice.

Key controls (Sapphire names/defaults):
- Grid: `boxes_x` 24, `boxes_y` 16, `grid_size` 1, `grid_size_x` 1, `grid_size_y` 0.75, `shift` [0,0] (frame fractions).
- Lines: `line_width` 1.16 px, `h_line_rel_width` 1, `v_line_rel_width` 1, `major_line_spacing` 4 (0 = no major lines), `major_line_width` 2.5.
- Appearance: `brightness` 1, `color`, `grid_opacity` 1, `bg_brightness` 1, `combine` Over | Exclusion | Grid Only.
- 3D: `latitude` -89..89 (positive tilts the top edge away), `swing`, `roll` (same effect when latitude = 0), `z_dist` (higher = smaller/farther), `tele_lens_width` 0.2..3 (higher = zoom in with less perspective).
- Opacity & mask: `opacity` Normal | All Opaque | As Premult; `mask_use` Luma | Alpha, `blur_mask` 0.05, `invert_mask`, `use_mask` (off by default; turn on and pass `--effect-input mask=<png>` to restrict the grid; white = result, black = source).

Presets: `classic_perspective`, `blueprint_fine`, `neon_floor`, `golden_exclusion`, `grid_only_roll`, `tele_shift`, `fine_premult`, `masked_portal` (needs mask input).

Tips:
- Small frames (64-128 px): use fewer boxes (6-12) so cells stay visible; the default 24x16 is dense on tiny frames.
- For a floor look, tilt with `latitude` 45-65, raise `z_dist` slightly and use `shift` to slide the plane up/down.
- Keep `use_mask` off unless a mask image is actually supplied; when on without an input, missing mask samples read as 0 and the original source is returned (or the whole frame with `invert_mask`).
- Output is premultiplied RGBA8 at source dimensions.
