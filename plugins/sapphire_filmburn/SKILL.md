---
name: mainfx-sapphire-filmburn
description: mainfx-sapphire-filmburn usage notes for the NinoCut MainFX suite.
---

# Sapphire FilmBurn

Use `com.themikudev.mainfx.sapphire_filmburn` for a clean-room Sapphire 2027 FilmBurn look. Source is the current image; optional input `mask` is used only when `use_mask` is true. Output rgba8, same dimensions.

## Key parameters
- **Flashes** (`f1_*`, `f2_*`, `f3_*`, enabled by default): `size`, `stretch`, `rotation`, `brightness`, `center`, `outer_color`/`inner_color`, `midpoint`, `softness`, `shape` Circle/Polygon, `num_sides` 3..16, `noise_amp`/`noise_freq`/`noise_freq_rel_y`, `flicker_amp`/`flicker_freq`, `motion_style` Linear/Wave, `motion_amount`/`motion_angle`/`motion_freq`/`motion_delay`. Combine with `flashes_combine`: Normal, Add (default), Screen, Mult, Overlay.
- **Leader** (`leader_enable` off): `leader_style` Countdown/Text/Sync Mark, `leader_amount` 0..1, `leader_persistence` frames, `leader_opacity`, `leader_center`, `leader_size`, `vary_leader_size`, `vary_leader_pos`, `leader_color`, `leader_glow_brightness`, `leader_combine`, `leader_seed`.
- **Writing** (`writing_enable` off): `writing_style` Horizontal Text/Vertical Text/Wax Pencil, `writing_amount`, `writing_persistence`, `writing_opacity`, `writing_center`, `writing_size`, `vary_writing_size`, `vary_writing_pos`, `writing_color`, `writing_glow_brightness`, `writing_combine`, `writing_seed`.
- **Edges** (`edges_enable` off): `edges_style` Sprockets Vertical A (6) / Vertical B (10) / Single Vertical Sprocket, `edges_center`, `edges_size`, `vary_edges_pos`, `edges_outline_color`, `edges_center_color`, `edges_glow_brightness`, `edges_outline_combine`, `edges_center_combine`.
- **Scratches** (`scratches_enable` on): `scratches1_amount`/`scratches2_amount` (up to 6 lines each), `scratches1_length`/`scratches2_length`, `scratches_width`, `vary_scratches_width`, `scratches_opacity`, `scratches_roughness`, `scratches_rough_freq`, `gaps`, `gaps_frequency`, `scratches_area_center`, `scratches_area_width`, `weave_amount`, `weave_frequency`, `scratches1_color`/`scratches2_color`, `scratches_combine`.
- **Hairs & stains** (`hairs_stains_enable` on): `hairs_amount` (up to 6), `hairs_persistence`, `hairs_wiggle_amp`, `hairs_wiggle_freq`, `hairs_size`, `vary_hairs_size`, `hairs_opacity`, `hairs_color`, `hairs_combine`; `stains_density`, `stains_size`, `vary_stains_size`, `stains_opacity`, `stains_color1`/`stains_color2`, `stains_combine`.
- **Dust** (`dust_enable` on): `dust_density` 0..2000 (default 140), `dust_size`, `vary_dust_size`, `dust_opacity`, `dust_color1`/`dust_color2`, `dust_combine`.
- **Grain** (`grain_enable` on): `grain_amp` 0..2, `grain_size`, `grain_blur`, `grain_amp_darks`, `grain_amp_mids`, `grain_amp_brights`, `grain_mono`.
- **Glow / Seed / Mask**: `glow_width`, `glow_width_red`/`glow_width_green`/`glow_width_blue`, `seed`; `use_mask` off + optional `mask` input, `mask_use` Luma/Alpha, `blur_mask`, `invert_mask`.

## Presets
`classic_burn`, `silent_leader`, `wax_notes_and_sprockets`, `heavy_damage`, `clean_flash_only`, `faded_archival`, `countdown_text_frame`.

## Notes
- Combine modes: Normal, Add, Screen, Mult, Overlay, Stencil Luma (Stencil Luma only on element layers; flashes support the first five).
- Patterns are deterministic from `seed` and `frame`/`time`. Leader/writing events are keyed by `floor(frame / persistence)`; hair events by `floor(frame / hairs_persistence)`; scratches/dust/stains evolve with frame and time.
- Mask blend uses raw Source (not flash-burned source) where the matte is black. At 0 leader/writing probability those layers skip.
- Clean-room approximations: glyphs are procedural marks; all geometry is bounded. 5 passes total, no external assets.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_filmburn --effect-preset silent_leader --effect-params '{"leader_enable":true,"f1_brightness":1.4}' --effect-input mask=matte.png`.
