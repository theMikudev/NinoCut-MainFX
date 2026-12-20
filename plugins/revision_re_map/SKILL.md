---
name: mainfx-revision-re-map
description: RE:Map (revision_re_map) usage notes for the NinoCut MainFX suite.
---

# RE:Map

Use `com.themikudev.mainfx.revision_re_map` for UV map rerendering, 2D displacement mapping, screen-coordinate UV ramp generation and four-corner perspective planar mapping. Pick `mode` = `UV Map`, `Displace` or `Planar`. Supply maps with `--effect-input map=<image>` and optional textures with `--effect-input texture=<image>`; both fall back to the source layer when omitted.

## Quick use

- Presets: `uv_remap`, `uv_tiled_repeat`, `uv_mirror_nearest`, `check_uv_map`, `displace_blue_mod`, `show_vectors`, `uv_ramp_generator`, `displace_screen_coords`, `planar_pin`, `planar_inverse_texture`, `planar_feathered`.
- UV Map: `check_uv`, `uv_alpha_transparency` (straight UVs; alpha = transparency), `tiling` = Clamp/Repeat/Mirror, `sampling` = Nearest/Bilinear. UV convention: red = U 0..1 left-to-right, green = V 0..1 bottom-to-top.
- Displace: `warp_amount` (0..4, default 1), `displacement_scale` (0..500 px, default 50), `modulation_channel` = Luminance/Red/Green/Blue/Alpha/None (default Blue), `process_mode` = Normal/Show Vectors, `apply_to_screen_coords` (outputs a UV ramp of the displaced screen coordinate; zero gain = pure ramp).
- Planar: `corner_top_left`, `corner_top_right`, `corner_bottom_right`, `corner_bottom_left` (normalized frame coordinates), `mapping_direction` = Pin Texture to Quad / Texture from Quad, `blend` 0..100 % (0 = early-out).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Early-outs: missing map in UV Map/Displace, Blend 0, zero displacement vector, zero Warp Amount in normal Displace, transparent UV texels, Check UV and Show Vectors diagnostics.
- Clean-room approximations: closed-form projective homography for Planar; R/G 0.5-centered vector field times one modulation channel for Displace; straight UV unpremultiplication; 8-bit RGBA8 inputs only. No supersampling, mipmapping, adaptive sharpening, Smear/Feedback, Distort/Transform modes or caricature.
- Fuel: single shader, no passes/loops, 6-8 reads per pixel on active paths (UV 3 map + 4 texture; Displace 2-4 map + 4 source; Planar 4 texture/planar + 4 source), diagnostics cheaper.
