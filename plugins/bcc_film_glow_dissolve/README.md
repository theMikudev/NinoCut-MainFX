# BCC+ Film Glow Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_film_glow_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Film Glow Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass passes, glow and grading.
2. **Pass `fg_mix` (rgba32f).** Timed underlying dissolve: `d = clamp(0.5 + (t-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)` mixing source and `to`.
3. **Pass `fg_glow` (rgba32f).** Extracts the glow source from `fg_mix`: unpremultiplies, applies Glow Desaturation toward luma, picks the Glow Matte Type channel (Luma/Red/Green/Blue/Alpha) and thresholds each RGB channel with `smoothstep(thr + Threshold Color_c, thr + Threshold Color_c + 0.25, matte)`. Glow From Alpha selects Color, Alpha or Color and Alpha masks. Stores thresholded glow color in RGB and the max matte in alpha.
4. **Glow envelope.** `u` blends toward `t^2` (Ease In), `1-(1-u)^2` (Ease Out), then smoothstep (Ease Mid); `env = (4u(1-u))^(1 + Ease Mid)`. Glow radius and intensity are scaled by `env`, so the film glow rises automatically during the transition and peaks at the midpoint to mask the dissolve, and is zero at both ends.
5. **Bounded glow blur (shader).** A 3x3 grid of 9 nearest pass taps on `fg_glow` with weights 4/16 (center), 2/16 (axial) and 1/16 (corner). Base radius = Glow Radius x Glow Radius X/Y x `env`; RGB Independent Glows applies Red/Green/Blue Scale x per-channel X/Y factors. Edge Handling skips out-of-frame taps (Transparent, max 27 reads), clamps them (Repeat) or mirrors them (Reflect). Glow Color and Glow Intensity (x `env`) scale the result.
6. **Composite (View=Output).** Glow Apply Mode: Screen (default), Add, Lighten or Overlay. Glow Under Source blends between glow-over and glow-under (source over glow using source alpha). Glow Boost Alpha lifts alpha of non-opaque pixels from the glow spread; under-source compositing adds glow alpha. RGB is limited to output alpha. View also offers Glow, Threshold and Dissolve diagnostics.
7. **Color Correct Group.** Applied to the Output view only, weighted by `env`: per-channel gains, Temperature (+/-20% R/B), Cyan/Magenta (+/-10% R/B vs G), Rec.709 saturation, hue rotation, brightness, contrast around 0.5 and gamma.

### Clean-room approximations and limits

- The research notes list 41 controls in 4 groups but publish no kernels, defaults or ranges. View's four modes are modeled as Output/Glow/Threshold/Dissolve; the 3x3 cross/grid glow kernel, 0.25 smoothstep threshold softness, envelope scaling, grade constants and all defaults/ranges are clean-room choices.
- Per-axis RGB scale sliders act as multipliers on the uniform channel scale and are only active when RGB Independent Glows is enabled.
- HUD-only OSC Enable, GPU Rendering, Mocha/Pixel Chooser, Compare Mode, Mix with Original and Preserve Alpha are omitted.
- **Taps / fuel:** 2 passes + shader. `fg_mix`: 8 channel reads; `fg_glow`: 4 pass reads; shader: 1 center matte pass read + up to 9 taps x 3 channels = 27 nearest pass reads (fewer with Transparent edges). No loops over inputs; bounded constant work inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| view | enum | "Output" | Output, Glow, Threshold, Dissolve | Film Glow Group |
| glow_intensity | float | 120 | 0..400 | Film Glow Group |
| glow_color | color | "#ffffff" | - | Film Glow Group |
| glow_radius | float | 20 | 1..200 | Film Glow Group |
| glow_radius_x | float | 1 | 0.1..4 | Film Glow Group |
| glow_radius_y | float | 1 | 0.1..4 | Film Glow Group |
| glow_desaturation | float | 0 | 0..100 | Film Glow Group |
| glow_threshold | float | 50 | 0..100 | Film Glow Group |
| glow_from_alpha | enum | "Color" | Color, Alpha, Color and Alpha | Film Glow Group |
| glow_boost_alpha | float | 0 | 0..100 | Film Glow Group |
| glow_under_source | float | 0 | 0..100 | Film Glow Group |
| edge_handling | enum | "Repeat" | Transparent, Repeat, Reflect | Film Glow Group |
| rgb_independent | bool | false | - | Film Glow Group |
| red_scale | float | 1 | 0.25..4 | Film Glow Group |
| red_scale_x | float | 1 | 0.1..4 | Film Glow Group |
| red_scale_y | float | 1 | 0.1..4 | Film Glow Group |
| green_scale | float | 1 | 0.25..4 | Film Glow Group |
| green_scale_x | float | 1 | 0.1..4 | Film Glow Group |
| green_scale_y | float | 1 | 0.1..4 | Film Glow Group |
| blue_scale | float | 1 | 0.25..4 | Film Glow Group |
| blue_scale_x | float | 1 | 0.1..4 | Film Glow Group |
| blue_scale_y | float | 1 | 0.1..4 | Film Glow Group |
| glow_matte_type | enum | "Luma" | Luma, Red, Green, Blue, Alpha | Film Glow Group |
| threshold_color | color | "#000000" | - | Extras Group |
| glow_apply_mode | enum | "Screen" | Screen, Add, Lighten, Overlay | Extras Group |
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
| to | image | yes | Incoming clip; dissolved in beneath the auto-animated film glow. |

## Presets

`film_mid`, `soft_halation`, `heavy_bloom`, `anamorphic_blue`, `rgb_split_glow`, `under_source_fade`, `glow_only`, `warm_film`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_film_glow_dissolve --check --json
Build.exe --dir plugins/bcc_film_glow_dissolve --out dist/bcc_film_glow_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_film_glow_dissolve --effect-preset anamorphic_blue --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
