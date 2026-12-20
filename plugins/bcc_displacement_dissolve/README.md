# BCC+ Displacement Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_displacement_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Displacement Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip; an optional **`map`** input (role `map`) supplies a displacement map when Map Layer is `Map Input`. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass passes, map sampling, glitch and grading.
2. **Animation Tuning.** Progress `t` is shaped by Ease In, Ease Out and Ease Mid into `u`; the displacement/glitch envelope is `env = (4u(1-u))^(1 + Ease Mid)`, so displacement intensity changes automatically, peaks mid-transition and vanishes at both ends. The underlying dissolve is timed by Dissolve Duration: `d = clamp(0.5 + (t-0.5)/max(dd/100, 0.0001), 0, 1)`.
3. **Glitch Group (timed, deterministic).** Frame `f = round(frame)`, glitch cycle `ci = floor(f / glitch_interval)`. Each cycle has a randomized start (Interval Randomness), duration `glitch_duration` randomized by Duration Randomness (Duration Mode Average multiplies duration by `0.5 + Glitch Intensity/100`), intensity scaled by Intensity Randomness, and a peak-shaped envelope around Shift Peak Position. Active glitches (Glitch On, Apply To != Off) add:
   - *Shift Group*: horizontal shift bands (band height from Density, run grouping from Run Length) offset by Shift Amount (12% of width at 100), a frame-height Skew, per-row Jitter and vertical Line Duplication;
   - *Block Damage Group*: grid blocks of Block Size px displaced in x/y with coverage from Block Damage Intensity (scaled by Block Run Length) and kept alive by Block Minimum Intensity; damaged blocks selected by Pattern Amount get an extra horizontal pattern shift scaled by Pattern Opacity.
   - Edge Mode (Zero / Tile / Reflect / Clamp) applies to all layer samples while a glitch is active.
4. **Map Transform Group.** Output pixel `(x,y)` is normalized, cropped inward by Crop%, offset by Position (normalized), anchored at Anchor in aspect-corrected space, inverse-sheared (Shear X/Y), inverse-rotated (Rotate) and inverse-scaled (Scale X/Y) to produce map pixel coordinates. Map Edge Mode selects Transparent (zero outside), Repeat (clamp), Reflect (mirror) or Wrap (tile).
5. **Map Layer and Map Processing.** Map Layer chooses Source, To, Map Input (optional `map`; falls back to Procedural Noise when unavailable) or Procedural Noise (two FBM3 fields drifting with `t`, frequency Procedural Scale, Noise Seed). A bounded 5-tap cross pre-blur (weights 2-1-1-1-1, radius Pre Blur% x 8% of min dimension) is skipped when Pre Blur is 0. Averaged values pass Map Black/White Level normalization, Map Gamma and Blur Threshold smoothstep.
6. **Displacement Group.** Horiz/Vert Channel (Red, Green, Blue, Alpha, Luma or constant White) minus their Reference Levels drive `dx = clamp(displacement * horiz_displacement * (H - ref) * env, +/-0.35*min(w,h))` and the vertical analogue. Per-channel Red/Green/Blue/Alpha Amount multipliers offset each output channel independently.
7. **Pinning / Apply To.** Dissolve displaces both layers with the same offsets; Outgoing displaces only source; Incoming only `to`; Incoming and Outgoing displaces both with opposite offsets; Off disables displacement and glitch (plain dissolve). Samples are nearest; displaced samples outside the frame are zeroed for edge modes with zero/transparent handling.
8. **Color Correct Group.** When Enable is on and any value is non-neutral, unpremultiplied color is graded: channel gains, Temperature (+/-20% R/B), Cyan/Magenta (+/-10% R/B vs G), Rec.709 saturation, hue rotation, brightness, contrast around 0.5 and gamma; RGB is limited to alpha.

### Clean-room approximations and limits

- The research notes list 103 controls in 9 groups without formulas, defaults or ranges. The inverse transform chain (single Crop instead of separate Top/Bottom/Left/Right crops; shear as small-angle inverse; no corner pin / perspective camera), glitch timing and band/block formulas, procedural map fields, envelope scaling, grade constants and every numeric default/range are clean-room choices. Map Transform Corner Pin, Position Z/Anchor Z/Camera, Gang Scale, Wrap details and the Color Correct Enable default are simplified as described above.
- `glitch_interval` (1..60 frames, default 8) is a clean-room helper for the documented Interval Randomness; `duration_mode` Average and `block_run_length` / `pattern_*` are simplified approximations. Glitch offsets are applied to every sampled layer; when a glitch is active its Edge Mode takes over from the Displacement Edge Mode.
- HUD-only OSC Enable, GPU Rendering, Mocha/Pixel Chooser masking, Compare Mode, Mix with Original and Preserve Alpha are omitted.
- **Taps / fuel:** one shader pass. Map sampling: 1 tap (4 channel reads) or 5 taps (20 channel reads) for Source/To/Map Input, or 0 reads + 2 FBM3 evaluations for Procedural Noise. Layer sampling: up to 4 channel reads per layer (8 total). Bounded loops (5 map taps) and closed-form hashes; constant bounded work inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| crop | float | 0 | 0..50 | Map Transform Group |
| position | vec2 | [0,0] | - | Map Transform Group |
| scale_x | float | 1 | 0.1..4 | Map Transform Group |
| scale_y | float | 1 | 0.1..4 | Map Transform Group |
| rotate | float | 0 | -180..180 | Map Transform Group |
| shear_x | float | 0 | -100..100 | Map Transform Group |
| shear_y | float | 0 | -100..100 | Map Transform Group |
| anchor | vec2 | [0.5,0.5] | - | Map Transform Group |
| map_transform_edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect, Wrap | Map Transform Group |
| pre_blur | float | 0 | 0..100 | Map Processing Group |
| blur_threshold | float | 0 | 0..100 | Map Processing Group |
| map_black_level | float | 0 | 0..1 | Map Processing Group |
| map_white_level | float | 1 | 0..1 | Map Processing Group |
| map_gamma | float | 1 | 0.1..4 | Map Processing Group |
| displacement | float | 100 | 0..200 | Displacement Group |
| horiz_channel | enum | "Red" | Red, Green, Blue, Alpha, Luma, White | Displacement Group |
| horiz_displacement | float | 60 | -500..500 | Displacement Group |
| horiz_reference_level | float | 0.5 | 0..1 | Displacement Group |
| vert_channel | enum | "Green" | Red, Green, Blue, Alpha, Luma, White | Displacement Group |
| vert_displacement | float | 60 | -500..500 | Displacement Group |
| vert_reference_level | float | 0.5 | 0..1 | Displacement Group |
| red_amount | float | 100 | 0..200 | Displacement Group |
| green_amount | float | 100 | 0..200 | Displacement Group |
| blue_amount | float | 100 | 0..200 | Displacement Group |
| alpha_amount | float | 100 | 0..200 | Displacement Group |
| disp_edge_mode | enum | "Reflect" | Transparent, Repeat, Reflect, Wrap | Displacement Group |
| glitch_on | bool | false | - | Glitch Group |
| global_seed | float | 0 | 0..9999 | Glitch Group |
| glitch_intensity | float | 50 | 0..100 | Glitch Group |
| intensity_randomness | float | 0 | 0..100 | Glitch Group |
| interval_randomness | float | 0 | 0..100 | Glitch Group |
| glitch_duration | float | 3 | 1..30 | Glitch Group |
| duration_randomness | float | 0 | 0..100 | Glitch Group |
| duration_mode | enum | "Actual" | Actual, Average | Glitch Group |
| glitch_interval | float | 8 | 1..60 | Glitch Group |
| glitch_edge_mode | enum | "Reflect" | Zero, Tile, Reflect, Clamp | Glitch Group |
| block_damage_intensity | float | 50 | 0..100 | Block Damage Group |
| block_min_intensity | float | 0 | 0..100 | Block Damage Group |
| block_run_length | float | 50 | 0..100 | Block Damage Group |
| block_size | float | 48 | 8..256 | Block Damage Group |
| pattern_amount | float | 0 | 0..100 | Block Damage Group |
| pattern_opacity | float | 0 | 0..100 | Block Damage Group |
| shift_intensity | float | 50 | 0..100 | Shift Group |
| shift_peak_position | float | 50 | 0..100 | Shift Group |
| line_duplication | float | 0 | 0..100 | Shift Group |
| shift_amount | float | 50 | 0..100 | Shift Group |
| shift_density | float | 50 | 0..100 | Shift Group |
| shift_run_length | float | 50 | 0..100 | Shift Group |
| shift_skew | float | 0 | -100..100 | Shift Group |
| shift_jitter | float | 30 | 0..100 | Shift Group |
| map_layer | enum | "Source" | Source, To, Map Input, Procedural Noise | Pinning Group |
| procedural_scale | float | 3 | 0.5..16 | Pinning Group |
| noise_seed | float | 0 | 0..9999 | Pinning Group |
| apply_to | enum | "Dissolve" | Dissolve, Outgoing, Incoming, Incoming and Outgoing, Off | Pinning Group |
| color_correct_enable | bool | true | - | Color Correct Group |
| hue | float | 0 | -180..180 | Color Correct Group |
| saturation | float | 100 | 0..400 | Color Correct Group |
| brightness | float | 0 | -100..100 | Color Correct Group |
| contrast | float | 100 | 0..400 | Color Correct Group |
| gamma | float | 1 | 0.1..4 | Color Correct Group |
| temperature | float | 0 | -100..100 | Color Correct Group |
| cyan_magenta | float | 0 | -100..100 | Color Correct Group |
| red | float | 100 | 0..400 | Color Correct Group |
| green | float | 100 | 0..400 | Color Correct Group |
| blue | float | 100 | 0..400 | Color Correct Group |
| ease_in | float | 0 | 0..100 | Animation Tuning Group |
| ease_mid | float | 0 | 0..100 | Animation Tuning Group |
| ease_out | float | 0 | 0..100 | Animation Tuning Group |
| dissolve_duration | float | 100 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip; dissolved in through the displacement field. |
| map | map | no | Optional displacement map used when Map Layer is Map Input. |

## Presets

`half_default`, `glitch_peak`, `glitch_blocks_only`, `noise_flow`, `outgoing_only`, `opposing_layers`, `map_transform`, `transparent_warm`, `plain_grade`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_displacement_dissolve --check --json
Build.exe --dir plugins/bcc_displacement_dissolve --out dist/bcc_displacement_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_displacement_dissolve --effect-preset noise_flow --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
