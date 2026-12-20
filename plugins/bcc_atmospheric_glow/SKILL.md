---
name: mainfx-bcc-atmospheric-glow
description: mainfx-bcc-atmospheric-glow usage notes for the NinoCut MainFX suite.
---

# BCC+ Atmospheric Glow

Use `com.themikudev.mainfx.bcc_atmospheric_glow` as a single-filter atmosphere stack: film glow + flicker + fog + grain + orbs + vignette + color correction. For deep control of one family prefer `bcc_film_glow`, `bcc_light_flicker`, `bcc_grain` or `bcc_orbs`.

## Groups and key parameters
- The Glow Group: `view` (Output/Glow/Threshold), `glow_intensity` 0..300% (60), `glow_color`, `glow_radius` px (20), `glow_threshold` % (45), `glow_from_alpha` (Off/Color and Alpha/Alpha Only), `glow_under_source` %, `glow_edge_mode`, `glow_rgb_independent` + `glow_red_scale`/`glow_green_scale`/`glow_blue_scale`, `glow_blend_mode` (Screen default).
- The Flicker Group: `flicker_enable` (true), `flicker_speed` (2), `flicker_amount` % (10), `flicker_type` (Smooth/Spiky/Linear), `flicker_style`, `flicker_randomness`, `flicker_intensity_randomness`, `flicker_noise`, `flicker_seed`.
- The Smoke/Fog Group: `fog_enable` (false), `fog_opacity` (30), `fog_scale` (2), `fog_speed` (0.5), `fog_contrast` (30), `fog_color`, `fog_seed`.
- Grain Group: `grain_enable` (false), `grain_monochrome` (true), `grain_size` (1.5), `grain_red_amount`/`grain_green_amount`/`grain_blue_amount`, `grain_softness`, `grain_seed`.
- Orbs Group: `orbs_enable` (false), `orbs_count` (8), `orbs_scale` (10), `orbs_intensity` (50), `orbs_color`, `orbs_color_randomness`, `orbs_falloff`, `orbs_illumination_radius`, `orbs_speed`, `orbs_seed`.
- Post Color Correct Group: `cc_enable` (false) + `cc_hue`, `cc_saturation`, `cc_brightness`, `cc_contrast`, `cc_gamma`, `cc_temperature`, `cc_cyan_magenta`, `cc_red`, `cc_green`, `cc_blue`.
- Vignette Group: `vignette_enable` (false), `vignette_color`, `vignette_opacity`, `vignette_size`, `vignette_softness`; plus `mix_with_original` and `gpu_rendering` (parity no-op).

## Presets
`atmospheric_default`, `hazy_morning`, `dusty_projector`, `neon_rain_glow`, `golden_film_bloom`, `clean_atmosphere`.

## Notes
- 3 glow passes (prep + 5-tap H + 5-tap V) + final shader; source-sized RGBA8 output.
- Omitted: Volumetric Rays and Prism groups, smoke sub-group, matte/curve views; simplified flicker/orbs relative to the standalone plugins (see README.md).
- Defaults are clean-room choices; every formula is documented in README.md.
