---
name: mainfx-sapphire-beauty
description: mainfx-sapphire-beauty usage notes for the NinoCut MainFX suite.
---

# Beauty

Use `com.themikudev.mainfx.sapphire_beauty` (Beauty) for skin-region smoothing, color correction, soft focus and glow.

- Skin detection: `enable_skin_detection` (default on), `skin_color` (default #bf7f58 = rgb [0.749, 0.498, 0.345]), `luma_range` (0.4), `chroma_range` (0.2), `rel_orange` (1), `rel_purple` (0.3), `range_softness` (0.75), `clip_white` (1), `clip_black` (0), `post_blur` (0 px). `show_color_helper` is a UI-only parity toggle.
- Optional matte input (`--effect-input matte=<image>`, auto-detected) multiplies the skin matte (or is the sole matte when detection is off): `matte_use` Luma|Alpha, `blur_matte` (0), `invert_matte`.
- Face region: `suppress_bg` (off), `face_center` (vec2 [0,0], frame-center offset in frame heights), `face_radius` (0.4 x frame height), `face_rel_height` (1.33), `face_softness` (0.1), `face_rotate` (deg). `show_face_widget` is UI-only.
- Smoothing: `blur_amount` (0.056 frame-fraction width, capped 0..4), `edge_threshold` (0.1; rejects taps differing more in RGB), `pore_size` (0.01; detail retention mix = clamp(pore_size*20, 0, 0.8)).
- Focus/glow: `soft_focus` (0), `glow_width` (0.1), `glow_brightness` (0.1), `glow_threshold` (0.2), `glow_color` (#ffffff). Soft Focus and Glow share one 5-tap blur of width max(soft_focus, glow_width).
- Color: `soften_shadows` (0.2; positive lifts shadows, negative deepens), `shadow_thresh` (0.6), `reduce_shine` (0), `shine_saturation` (1), `shine_thresh` (0.9), `hue_shift` (revolutions), `saturation` (1.1, -2..8), `brightness` (1), `tint` (#ffffff).
- Result: `mix_with_source` (0..1), `opacity` Normal|All Opaque|As Premult. `show` = Final | Skin Detect Matte | With Garbage Matte | Skin | Skin with Garbage Matte.
- Presets: documented_defaults, gentle_skin, glamour_smooth, younger_look, dramatic_contrast, face_only, warm_glow, matte_only_skin, uniform_soft_beauty, premult_fast, all_opaque_clean.
- Limits: 5 passes + shader; fixed 5-tap nearest taps; skin detector, pore retention, glow and face region are documented clean-room approximations, not Sapphire's internal math.
