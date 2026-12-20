---
name: mainfx-sapphire-filmroll
description: mainfx-sapphire-filmroll usage notes for the NinoCut MainFX suite.
---

# FilmRoll

Use `com.themikudev.mainfx.sapphire_filmroll` for a vertical film-roll transition with archival damage. Required image input: `--effect-input to=<image>` (source = outgoing foreground, `to` = incoming clip).

- `progress` 0..1 (Film Percent, NOT 0..100); exact early-outs: effective 0 returns source, effective 1 returns `to`. `transition_dir` "Wipe Off to Bg" (default) / "Wipe On from Bg" reverses; `auto_trans=true` ramps by `frame/(duration*fps-1)`; `slow_in`/`slow_out` 0..1 (default 0.5) shape with a Hermite curve.
- Roll: `roll_speed` integer 1..8 (default 1; K scrolls K screen heights, incoming enters over the final screen height), `border_height` 0..1 (default 0.1), `glow_brightness` 0..4 (0.5), `glow_width` 0..1 (0.224), `damage_amount` 0..4 (2; fades at endpoints), `seed` 0..1000 (0.123), `motion_blur` 0..8 (0.5).
- Damage: stains (`stain_density` 0..16, `stain_size`, `stain_opacity`, `stain_color1` #000000, `stain_color2` #402000); dust (`dust_density` 0..200, `dust_size`, `dust_opacity`); hairs (`hairs` 0..8, `hair_size`, `hair_opacity`, `hair_color`); scratches (`scratches` 0..20, `scratch_width` 0.01..4, `scratch_opacity`, `scratch_roughness`, `gaps`, `weave_amount`, `weave_frequency`); shake (`shake_amplitude`, `shake_frequency`, `shake_jumpiness`, `shake_random`); vignette (`vignette_darkness`, `vignette_radius`, `vignette_edge_softness`, `vignette_rel_height`); flicker (`flicker`, `flicker_rand_amp`, `flicker_rand_freq`, `flicker_wave_amp`, `flicker_wave_freq`); defocus (`defocus`, `defocus_rand_amp`, `defocus_rand_freq`, `defocus_wave_amp`, `defocus_wave_freq`).
- Clean-room limits/fuel: single pass, nearest sampling, 5-tap nearest blur (center + vertical motion + cross defocus; max 20 image-input reads/pixel), plus 4 hair and 4 scratch hash slots. Host fuel = min(2,000,000,000,200,000,000+width*height*1024) in SDK 1.8.0; no manifest override.
- Presets: start, quarter_clean, half_defaults, half_clean, half_speed2, half_heavy_damage, half_linear_clean, half_borderless_damage, three_quarter, reverse_quarter, full. Example: `--effect-plugin com.themikudev.mainfx.sapphire_filmroll --effect-preset half_defaults --effect-input to=shot2.png`.
