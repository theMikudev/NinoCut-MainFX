---
name: mainfx-vfxs-shadow
description: VFX Shadow (vfxs__shadow) usage notes for the NinoCut MainFX suite.
---

# VFX Shadow

Use `com.themikudev.mainfx.vfxs__shadow` to cast a projected shadow from any source layer. Place the shadow plane with `axis_setup` (Bottom/Top/Left/Right/Custom), `axis_start`, `axis_end` and `slant_height` (normalized frame coordinates). The source is projected onto the base axis and extends to the Slant & Height point.

## Quick use

- Presets: `floor_shadow`, `soft_fade_shadow`, `long_afternoon`, `bent_shadow`, `double_color`, `displaced_shadow`, `top_axis_soft`, `shadow_only_clean`, `luma_light_cast`.
- Style: `shadow_source` (Alpha/Lightness/Luminance/Red/Green/Blue), `shadow_color`, `add_second_color` + `second_color`, `opacity`, `softness` (0..100 px, compact 5-tap cross, 0 = crisp early-out), `softness_aspect`, `softness_type` (Simple/Mipmap/Progressive Linear/Progressive Square), `fade_start`/`fade_length` (0..100 % of shadow length), `fade_type` (Square/Inverse Square/Linear), `scale_shadow`, `offset_shadow`.
- Bend: `enable_bend`, `bend_axis_center`, `bend_slant_height`, `seam_style` (Constant/Linear/Square/Inverse Square), `seam_size`, `seam_intensity`, `seam_color`.
- Blend: `gamma`, `brightness`, `random_seed`, `fade_noise`, `post_softness`, `shadow_only`, `source_opacity`, `blend_mode` (14 modes, default Normal = source-over-shadow).
- Displacement: pass `--effect-input displacement_map=<image>`; `use_for_displacement` (Luminance/Red/Green/Blue/Alpha), `displacement_horizontal`/`displacement_vertical` (px), `displacement_falloff`, `contour_detail` (int 1..8), `displacement_smooth` (0..50 px), `displacement_map_behavior` (Center Map/Stretch Map to Fit), `show_displacement_map` diagnostic.
- Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Early-outs: `softness = 0` skips blur taps; no map or zero displacement reads no map; `fade_noise = 0` skips noise; `show_displacement_map` skips shadow generation; zero matte skips color/blend math.
- Clean-room approximations: affine shadow-plane projection with a second bent segment; 5-tap cross softness with progress-scaled radius; level-quantized map displacement; Lightness = channel mean, Luminance = Rec.709 on premultiplied values; dither-based fade noise.
- Compatibility-only (stored, non-rendering): `clip_to_bounding_box` (frame clip is inherent), `axis_color`, `bend_axis_color`, all Motion Blur params (`motion_blur`, `shutter_angle`, `shutter_phase`, `motion_samples`), `render_method`.
- Fuel: one rgba32f matte pass (1-3 source reads, +2-10 reads only when displacement smoothing is on) + final shader (1 pass read crisp, 5 pass reads soft, +4 source reads). Full-frame HD with Softness > 0 and Smooth > 0 is the heaviest path; prefer padded regions.
