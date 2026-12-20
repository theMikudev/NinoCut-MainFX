---
name: mainfx-sapphire-sapphire-tvchannelchange
description: mainfx-sapphire-sapphire-tvchannelchange usage notes for the NinoCut MainFX suite.
---

# TVChannelChange

Use `com.themikudev.mainfx.sapphire_tvchannelchange` for a old-TV channel-change transition with dead air, static, interference, ghosting, hold roll, hum bars, color stripes and grade. Required image input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip).

## Key controls

- `progress` 0..1 (default 0.5); exact early-outs at effective 0 (source) and 1 (`to`). `transition_dir` Dissolve Off to Bg / Dissolve On from Bg; `auto_trans=true` uses frame/(duration*fps-1).
- Timeline: `reception` 0..8 (1.6), `dead_time_style` Black / Static Over Black (default) / Static Over Dissolve, `dead_time_duration` 0..1 (0.2), `dead_time_start` 0..1 (0; 1 = degrade outgoing then dead air).
- Artifacts: `interference_amp` (0.6), `ghosting` (0.6), `bars_brightness` (0.3), `color_stripes_amplitude` (0.2), `static_amplitude` (0.8), `static_density` 0.01..1 (0.7), `frequency` (1.28), `dots_speed` vec2 [100,-10], `jitter_amount` (10).
- Hold/TV: `horizontal_hold` (0.5), `vertical_hold` (0.8), `h_frequency` (1.25), `h_time_vary` (0.5), `h_octaves` 1..10 (3), `border_width` (0.05), `border_height` (0.1), `border_data` (1), `v_frequency` (2), `v_speed` (1), `v_random` (0.1), `tv_pixels` 1..4096 (720), `downsample` true.
- Grade: `hue_shift` -1..1, `saturation` (1), `scale_lights` (1), `offset_darks` (0), `tint_lights` #ffffff, `tint_darks` #000000, `seed` (0.123).
- Reception 0 + dead_time_duration 0 gives a clean hard switch. Use Static Over Dissolve during the dead window to keep both clips blending under static.

## Presets

- `classic_channel_change`: Documented defaults at 50%: Reception 1.6, Static Over Black, Dead Time Duration 0.2, Start 0, TV Pixels 720, Downsample on.
- `dead_air_static`: 10% progress inside the dead window with Static Over Black artifacts at full strength.
- `dead_air_dissolve`: 10% progress inside a Static Over Dissolve dead window: outgoing dissolves into incoming under heavy artifacts.
- `outgoing_bad_reception`: 50% with Dead Time Start 1 so the outgoing clip visibly degrades before dead air (lavfi-style bad signal look).
- `incoming_recovery`: 75% with classic timeline: incoming clip recovering with dipped reception.
- `clean_reception_hard_cut`: Reception 0 and Dead Time Duration 0 with Dead Time Start 0.5: a clean hard channel switch without artifacts.
- `heavy_interference`: Strong colorful interference, dense static, hum bars and color stripes at 25% into the incoming clip.
- `retro_tinted_roll`: Static Over Dissolve dead air with strong horizontal/vertical hold, coarse 360-line TV pixels, hue shift and warm tint lights/dark teal darks.

## Clean-room limits and fuel

- Sapphire documents controls and defaults but not internal formulas. Timeline/badness mapping, hold waveforms, ghost offset, hum-bar and color-stripe phases, static/interference patterns, scanline darkening and grade equations are clean-room NinoCut choices adapted from MainFX TV-style procedural patterns.
- Sapphire notes that these are typical artifacts and uses terms like semi-regular dots, rolling bars and multipath ghosts without exact scale formulas. NinoCut uses one echo rather than multiple ghost copies; Border Height describes static bright dots/lines. The dead interval is modeled as [Start*(1-Duration), Start*(1-Duration)+Duration] so Start 0 enters dead air immediately and Start 1 ends with dead air.
- The documented Flip/Download and some range-any controls are bounded here for predictable rendering (Reception 0..8, dead times 0..1, interference/ghosting/holds/bars/color stripes 0..4, Static Density 0.01..1, Frequency 0..500, Dots Speed components -5000..5000, Jitter 0..1000, H Frequency 0..64, H Octaves 1..10, V Frequency 0..64, V Speed -16..16, V Random 0..4, border sizes 0..1, Border Data 0..10, Hue Shift -1..1, Saturation 0..4, Scale Lights 0..8, Offset Darks -2..2, Tv Pixels 1..4096).
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All image sampling uses nearest lookup (filter 0); TV-pixel downsampling is nearest grid snapping.
- Single pass, no buffers/state, nearest sampling only. At most 6 image reads per active clip (3 main + 3 ghost) and at most 12 reads per pixel when source and to are both blended (Static Over Dissolve); Hold loops at most 10 iterations for H Octaves. Consumed fuel is dominated by the bounded hold loop and arithmetic. Host fuel = `min(2,000,000,000, 200,000,000 + width*height*1024)` in SDK 1.8.0; no manifest override.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_tvchannelchange --effect-preset classic_channel_change --effect-input to=shot2.png`.
