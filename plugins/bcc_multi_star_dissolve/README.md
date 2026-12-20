# BCC+ Multi-Star Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_multi_star_dissolve` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Multi-Star Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md` plus the suite's own transition conventions. No third-party code, binaries, textures or presets were used.

## Behavior

Clean-room BCC+ Multi-Star Dissolve transition: multi-point star glints grown from image highlights automatically conceal the dissolve between source and to, with spokes, size, angle, tint, matte controls, blend modes, color correction and animation tuning.

Transition contract: implicit `source` is the outgoing clip, required `--effect-input to=<image>` is the incoming clip, output is `rgba8` at source dimensions. `completion` 0..100 drives the transition; exact 0 returns the untouched source and exact 100 returns `to` through early-outs before any effect math runs. Internal sampling of `to` and internal taps are nearest-neighbour (`filter = 0`).

### Pipeline

- Animation tuning: `ease_in`, `ease_mid`, `ease_out` shape `u` and the bell envelope `env = (4u(1-u))^(1+ease_mid)`; `dissolve_duration` times the underlying dissolve mix `d` around the midpoint.
- Pass `ms_hl` (rgba32f): mixes `source` and nearest `to` by `d`, takes premultiplied Rec.709 luma and windows it with `matte_position` +/- `matte_range`/2 through smoothstep into a single-channel highlight matte (duplicated to R/G/B). Endpoints write zeros.
- Star gather: the final shader starts from `0.55 * matte` at the current pixel, then loops over `spokes` (2..8) full spoke lines rotated by `angle`. Along each line two radius fractions (0.34 and 0.70 of `reach`) are sampled in both directions with nearest `pass_r` taps (up to 32 pass reads). Each tap is weighted by `(1-f)^1.15 * (1 - 0.35*j)`, so highlights deposit light along every spoke through them and form multi-point stars.
- Star light: accumulated energy is soft-saturated with `1 - exp(-raw * 1.25)`, multiplied by `star_brightness`/100 and by the automatic transition envelope `env`, tinted by `color` (alpha included). Reach = `size`% * 0.36 * min(width,height) * (0.55 + 0.45*env), so the stars swell toward mid-transition and shrink toward the ends.
- Composite: with `star_under_source` off, stars are composited over the mixed clip with Screen (default, retains highlights) or Add, weighted by star alpha. With `star_under_source` on, stars are placed behind the clip: `alpha = ba + la*(1-ba)`, `rgb = base_premul + light*(1-ba)`, so opaque foreground/titles occlude them.
- Color Correct Group + Mix with Original: hue (luma-preserving matrix), saturation, RGB gains, temperature, cyan/magenta, brightness, contrast and gamma are applied to the straight composite; `mix_with_original` blends back toward the untouched underlying dissolve.

### Clean-room approximations and limitations

- The official BCC+ Multi-Star Dissolve page lists 25 controls across 4 groups with no published defaults, ranges, formulas or presets. This clean-room plugin implements 25 controls: the 19 renderable controls (Blend, star Brightness, Spokes, Size, Angle, Color, Position, Range, Star under Source, Hue, Saturation, overall Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue) plus `completion`, `mix_with_original` and the 4 Animation Tuning controls (the docs list Ease In/Mid/Out there; `dissolve_duration` is a clean-room convenience). OSC Enable, View Ease Curve and GPU Rendering are host/preview controls and are omitted.
- The renderable star Brightness is named `star_brightness` so it does not collide with the Color Correct group's overall `brightness`; both are documented.
- Stars are grown by gathering a highlight matte along full spoke lines with 2 radial steps per direction and nearest pass taps, rather than an unspecified production diffraction/glow kernel; soft saturation, reach scaling, tap decay and envelope coupling are original clean-room formulas.
- There is no separate per-star position control (none is documented); stars appear around real highlights of the mixed footage. All defaults, ranges and color choices are original clean-room values.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 % | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter from 0 to 100 to run the transition. Exact 0/100 return source/to through early-outs. |
| `blend` | enum | Screen | Screen / Add | Multi-Star Group | How star light combines with the dissolving image. Screen retains highlights; Add produces a stronger clipped glow. |
| `star_brightness` | float | 120 | 0..400 % | Multi-Star Group | Brightness multiplier of the generated multi-point stars (0 disables star generation). |
| `spokes` | int | 6 | 2..8 spokes | Multi-Star Group | Number of star spokes (2..8); each spoke is a full line through a highlight, with 2 radial taps per direction. |
| `size` | float | 35 | 0..100 % | Multi-Star Group | Star radius as a percentage of the short image side (reach = 0.36 * size% * min(w,h), swelling with the transition envelope). |
| `angle` | float | 0 | -180..180 degrees | Multi-Star Group | Rotates the star spokes around every highlight; most visible with spokes above 2. |
| `color` | color | #ffffff | - | Multi-Star Group | Tint color of the generated star shapes. |
| `matte_position` | float | 70 | 0..100 % | Matte Group | Luminance matte center used to extract highlights (100 targets the brightest pixels, 0 targets shadows). |
| `matte_range` | float | 35 | 0..100 % | Matte Group | Width of the luminance matte window (softness). Low values give a narrow tonal band; high values include more of the image. |
| `star_under_source` | bool | false | - | Matte Group | When enabled stars are composited behind the mixed clip so opaque regions occlude them on alpha images; off overlays stars over the transition. |
| `hue` | float | 0 | -180..180 degrees | Color Correct Group | Overall hue rotation of the transition in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..400 % | Color Correct Group | Overall color saturation (100 = neutral, 0 = grayscale). |
| `brightness` | float | 0 | -100..100 % | Color Correct Group | Additive brightness offset (0 = neutral). |
| `contrast` | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4 | Color Correct Group | Gamma applied as pow(x, 1/gamma) (1 = neutral). |
| `temperature` | float | 0 | -100..100 % | Color Correct Group | Color temperature: negative cools toward blue, positive warms toward orange. |
| `cyan_magenta` | float | 0 | -100..100 % | Color Correct Group | Cyan/magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 % | Color Correct Group | Red channel gain in percent (100 = neutral). |
| `green` | float | 100 | 0..400 % | Color Correct Group | Green channel gain in percent (100 = neutral). |
| `blue` | float | 100 | 0..400 % | Color Correct Group | Blue channel gain in percent (100 = neutral). |
| `mix_with_original` | float | 0 | 0..100 % | Color Correct Group | Shared Mix with Original: blends the graded result back toward the plain dissolve (0 = fully processed, 100 = original dissolve). |
| `ease_in` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the start of the transition. |
| `ease_mid` | float | 0 | 0..100 % | Animation Tuning group | Shapes the rate of change during the middle of the transition. |
| `ease_out` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the end of the transition. |
| `dissolve_duration` | float | 100 | 0..100 % | Animation Tuning group | Timing of the underlying dissolve relative to the effect; lower values concentrate the dissolve around the midpoint (100 = same timing as completion). |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied): outgoing / from clip.
- `to` (role `image`, required): incoming / reveal clip, supplied with `--effect-input to=<image>`.
- Output: `rgba8`, dimensions `same` as source; alpha follows the blended clips (premultiplied).

## Presets

- `six_point_screen`: Balanced six-spoke white stars screened over highlights at mid-transition. (`completion=50, spokes=6, star_brightness=130, size=38, color="#ffffff", blend="Screen"`)
- `add_warm_glint`: Warm golden additive stars from tight highlights. (`completion=50, blend="Add", color="#ffd9a0", star_brightness=190, size=42, matte_position=72, matte_range=28`)
- `cool_cross`: Four-spoke cool-blue cross glints rotated 45 degrees. (`completion=50, spokes=4, angle=45, color="#bfe3ff", size=46, star_brightness=150, blend="Screen"`)
- `under_source_title`: Eight-spoke stars composited behind the clip so titles and opaque foreground occlude them. (`completion=50, star_under_source=true, spokes=8, size=40, color="#fff2cc", blend="Screen"`)
- `eight_spoke_gold`: Dense eight-spoke gold stars with a warm punchy grade. (`completion=50, spokes=8, angle=22.5, color="#ffcf70", size=52, star_brightness=170, blend="Add", saturation=115, contrast=112, temperature=18, brightness=3`)
- `magenta_grade`: Five-spoke magenta stars with an animated saturated grade. (`completion=50, spokes=5, angle=12, color="#ff8ad8", size=36, hue=-18, saturation=130, contrast=115, gamma=1.08`)
- `full`: Fully transitioned: exact completion 100 returns the incoming image. (`completion=100`)

## Fuel and determinism

- Two passes. Pass `ms_hl` does 6 nearest input reads plus luma/smoothstep per pixel and writes zeros at endpoints. The final shader reads 1 matte center + up to 32 matte pass taps (spokes clamped to 8, 2 radii x 2 directions; loop skipped when star brightness or size is zero), plus 8 input reads for the underlying dissolve, then the shared Color Correct block and early-outs at 0 and 1.
- Total worst-case taps are fixed (<= 33 pass reads, no input gathers); lowering `spokes` reduces taps linearly.
- All randomness comes from explicit `hash1/hash2/noise2/fbm2` seeds plus `time`/`frame`; there is no ambient clock. Endpoints skip the entire effect path.

## Build (SDK 1.8.0)

```powershell
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_multi_star_dissolve' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_multi_star_dissolve' --out 'D:\fx\ninocut-fx-test\wave17\bcc_multi_star_dissolve\plugin.wasm' --no-package --json
```


