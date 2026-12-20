# BCC+ Mosaic Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_mosaic_dissolve` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Mosaic Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md` plus the suite's own transition conventions. No third-party code, binaries, textures or presets were used.

## Behavior

Clean-room BCC+ Mosaic Dissolve transition: animated mosaic pixel pattern over an eased dissolve with channel pre-blur, color smoothness, scramble, grid shifts, blend modes and an optional prism chromatic aberration stage plus color correction.

Transition contract: implicit `source` is the outgoing clip, required `--effect-input to=<image>` is the incoming clip, output is `rgba8` at source dimensions. `completion` 0..100 drives the transition; exact 0 returns the untouched source and exact 100 returns `to` through early-outs before any effect math runs. Internal sampling of `to` and internal taps are nearest-neighbour (`filter = 0`).

### Pipeline

- Animation tuning: `ease_in`, `ease_mid`, `ease_out` shape `u` and the bell envelope `env`; `dissolve_duration` times the underlying dissolve mix `d`.
- Pass `md_mix` (rgba32f): for each mosaic cell, the cell center is computed from the shifted grid: shifts = `shift_x/y + shift_drift_x/y * (2t - 1)`; cell size grows from 1 px to `size * size_x` / `size * size_y` under the transition envelope so the mosaic swells at mid-transition and collapses at the ends. `scramble` re-maps a hashed fraction of cells of `scramble_seed` to hashed random cells (animated in 10 Hz slots plus transition progress).
- Channel Blur Group: the mixed dissolve (nearest `source`/`to` taps) is sampled at the mosaic cell center through a bounded 5-tap cross filter (center + 4 neighbours) with per-channel radii. `blur_quality` selects tap weights: Box 1/1, Pyramid 2/2, Pyramid Smoother 4/1.5, Gaussian 0.4/0.2. Radii = `blur * 0.22% of frame` scaled by `blur_x/y`, the transition envelope, and per-channel multipliers (`blur_v` -> red, `blur_luma` -> green, `blur_u` -> blue, `blur_alpha` -> alpha), capped at 10% of the frame. `color_smoothness` adds a uniform pre-blur radius. `edge_mode` selects Transparent, Repeat (wrap) or Reflect (mirror) outside the frame.
- Blend: the mosaic layer (alpha `ma`) is composited over the base mixed pixel at the current pixel. Normal is premultiplied mosaic-over-base; Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten and Difference blend straight colors, then `blend_mix` mixes between Normal and the selected mode.
- Final shader: exact completion 0/1 early-outs first. For intermediate values it reads pass `md_mix`. If `prism_enable` is on and depth/weight are non-zero, a radial prism center moves from `prism_center_start` to `prism_center_end` (smoothstepped `u`), radial scale, spin angle and offset interpolate from start to end, and `prism_angle_delta` adds spin over `u - 0.5`. The radial weight `pow(clamp(r / (scale * 0.75)), 1 + 1.5 * falloff)` drives nearest pass taps for red (outward) and blue (inward) around the green center tap; `prism_weight` scales separation, Manual smooth mode quantizes the radial weight into 3..24 steps by `prism_smoothness`, and `prism_edge_mode` clamps/transparent/wraps/reflects taps. The Short/Mid/Long colors form a radial fringe gradient short -> mid -> long that tints the taps when depth is active.
- Color Correct group + Mix with Original: hue, saturation, RGB gains, temperature, cyan/magenta, brightness, contrast and gamma are applied to the straight prism/mosaic composite; `mix_with_original` blends back toward the untouched pass result (which for intermediate values is the mosaic dissolve).

### Clean-room approximations and limitations

- The official BCC+ Mosaic Dissolve page lists 69 controls across 6 groups with no published defaults, ranges, formulas or presets. This clean-room plugin implements 56 representative controls and omits OSC Enable, View Ease Curve, GPU Rendering, Lock Center Start/End (start/end are independent here) and separate Blur Quality modes beyond the 4 documented weight presets.
- Channel blur is a 5-tap cross approximation (not separable box/pyramid/Gaussian kernels); U/V luma-chroma taps are mapped directly to blue/red channel blur multipliers, not a YUV transform. Color Smoothness is folded into the same 5-tap cross radius.
- Scramble re-maps whole cells to hashed cell positions (with possible collisions) rather than shuffling pixel blocks within cells; it animates at 10 Hz slots so it evolves during playback.
- Prism chromatic aberration is implemented as three nearest pass taps (R displaced radially outward, G center, B inward) with a radial Short/Mid/Long color tint and smoothstep/manual quantization controls; it is a clean-room approximation of the official 3D depth/angle prism blur, not a 3D projection.
- Prism start/end center, scale, angle and offset are consolidated into start/end vec2/float pairs; all defaults, ranges and color choices are original clean-room values.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 % | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter from 0 to 100 to run the transition. Exact 0/100 return source/to through early-outs. |
| `blur_quality` | enum | Pyramid | Box / Pyramid / Pyramid Smoother / Gaussian | Channel Blur Group | Kernel weighting preset for the channel blur (Box 1/1, Pyramid 2/2, Pyramid Smoother 4/1.5, Gaussian 0.4/0.2). |
| `blur` | float | 10 | 0..100 % | Channel Blur Group | Main blur amount applied to the mixed dissolve before mosaicking; scales with the transition envelope. |
| `blur_x` | float | 1 | 0.1..4 x | Channel Blur Group | Horizontal scale of the blur radius. |
| `blur_y` | float | 1 | 0.1..4 x | Channel Blur Group | Vertical scale of the blur radius. |
| `blur_luma` | float | 1 | 0.1..4 x | Channel Blur Group | Blur multiplier for the luma-like green channel. |
| `blur_u` | float | 1 | 0.1..4 x | Channel Blur Group | Blur multiplier for the U (blue projection) channel, mapped to blue. |
| `blur_v` | float | 1 | 0.1..4 x | Channel Blur Group | Blur multiplier for the V (red projection) channel, mapped to red. |
| `blur_alpha` | float | 1 | 0.1..4 x | Channel Blur Group | Blur multiplier for the alpha channel. |
| `edge_mode` | enum | Repeat | Transparent / Repeat / Reflect | Channel Blur Group | How blur taps outside the frame are handled. |
| `color_smoothness` | float | 0 | 0..64 % | Mosaic Group | Additional pre-blur radius applied to all channels of the mixed dissolve before the mosaic step. |
| `size` | float | 24 | 1..512 pixels | Mosaic Group | Mosaic cell size in pixels at the transition midpoint (maintains square proportion via Size X/Y). |
| `size_x` | float | 1 | 0.25..4 x | Mosaic Group | Horizontal cell-size multiplier. |
| `size_y` | float | 1 | 0.25..4 x | Mosaic Group | Vertical cell-size multiplier. |
| `shift_x` | float | 0 | -512..512 pixels | Mosaic Group | Static horizontal shift of the mosaic grid in pixels. |
| `shift_y` | float | 0 | -512..512 pixels | Mosaic Group | Static vertical shift of the mosaic grid in pixels. |
| `shift_drift_x` | float | 0 | -512..512 pixels | Mosaic Group | Horizontal drift of the mosaic grid across the transition in pixels. |
| `shift_drift_y` | float | 0 | -512..512 pixels | Mosaic Group | Vertical drift of the mosaic grid across the transition in pixels. |
| `scramble` | float | 0 | 0..100 % | Mosaic Group | Fraction of mosaic cells that sample a hashed random cell instead of their own, shuffling the image. |
| `scramble_seed` | int | 1 | 0..9999 seed | Mosaic Group | Seed for the scramble permutation. |
| `blend_mode` | enum | Normal | Normal / Add / Multiply / Screen / Overlay / Soft Light / Hard Light / Darken / Lighten / Difference | Mosaic Group | How the mosaic layer is composited over the underlying dissolve. |
| `blend_mix` | float | 100 | 0..100 % | Mosaic Group | Blends the selected Blend Mode back toward Normal (100 = full selected mode). |
| `prism_enable` | bool | false | - | Prism Group | Enables the prism chromatic aberration stage in the final shader. |
| `prism_depth_delta` | float | 20 | -100..100 % | Prism Group | Overall change in prism depth across the transition; higher magnitude gives stronger chromatic distortion. |
| `prism_angle_delta` | float | 0 | -360..360 degrees | Prism Group | Overall change in clockwise spin angle during the transition. |
| `prism_smooth_mode` | enum | Automatic | Automatic / Manual | Prism Group | Automatic uses a continuous radial falloff; Manual quantizes it by Prism Smoothness. |
| `prism_smoothness` | float | 50 | 0..100 % | Prism Group | Manual prism smoothness: higher values give more radial steps (smoother), lower values give stepped offsets. |
| `prism_weight` | float | 60 | 0..100 % | Prism Group | Chromatic separation weight between the red/blue prism taps. |
| `prism_falloff` | float | 50 | 0..100 % | Prism Group | Biases the radial prism falloff between the center and the frame edges. |
| `prism_edge_mode` | enum | Repeat | Transparent / Repeat / Reflect | Prism Group | How out-of-frame prism taps are handled. |
| `prism_center_start` | vec2 | [0.5, 0.5] | normalized XY pair | Prism Group | Normalized prism center at the start of the transition. |
| `prism_center_end` | vec2 | [0.5, 0.5] | normalized XY pair | Prism Group | Normalized prism center at the end of the transition. |
| `prism_scale_start` | float | 1 | 0.1..4 x | Prism Group | Prism radial scale at the start of the transition. |
| `prism_scale_end` | float | 1 | 0.1..4 x | Prism Group | Prism radial scale at the end of the transition. |
| `prism_angle_start` | float | 0 | -360..360 degrees | Prism Group | Prism rotation at the start of the transition. |
| `prism_angle_end` | float | 0 | -360..360 degrees | Prism Group | Prism rotation at the end of the transition. |
| `prism_offset_start` | float | 0 | -100..100 % | Prism Group | Prism depth offset at the start of the transition. |
| `prism_offset_end` | float | 0 | -100..100 % | Prism Group | Prism depth offset at the end of the transition. |
| `prism_short_color` | color | #3366ff | - | Prism Colors Group | First color of the prism fringe gradient (short wavelengths, near the center). |
| `prism_mid_color` | color | #33cc66 | - | Prism Colors Group | Middle color of the prism fringe gradient. |
| `prism_long_color` | color | #ff4433 | - | Prism Colors Group | Last color of the prism fringe gradient (long wavelengths, far from the center). |
| `hue` | float | 0 | -180..180 degrees | Color Correct group | Overall hue rotation of the transition in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..400 % | Color Correct group | Overall color saturation (100 = neutral, 0 = grayscale). |
| `brightness` | float | 0 | -100..100 % | Color Correct group | Additive brightness offset (0 = neutral). |
| `contrast` | float | 100 | 0..400 % | Color Correct group | Contrast around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4 | Color Correct group | Gamma applied as pow(x, 1/gamma) (1 = neutral). |
| `temperature` | float | 0 | -100..100 % | Color Correct group | Color temperature: negative cools toward blue, positive warms toward orange. |
| `cyan_magenta` | float | 0 | -100..100 % | Color Correct group | Cyan/magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 % | Color Correct group | Red channel gain in percent (100 = neutral). |
| `green` | float | 100 | 0..400 % | Color Correct group | Green channel gain in percent (100 = neutral). |
| `blue` | float | 100 | 0..400 % | Color Correct group | Blue channel gain in percent (100 = neutral). |
| `mix_with_original` | float | 0 | 0..100 % | Color Correct group | Shared Mix with Original: blends the graded result back toward the plain dissolve (0 = fully processed, 100 = original dissolve). |
| `ease_in` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the start of the transition. |
| `ease_mid` | float | 0 | 0..100 % | Animation Tuning group | Shapes the rate of change during the middle of the transition. |
| `ease_out` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the end of the transition. |
| `dissolve_duration` | float | 100 | 0..100 % | Animation Tuning group | Timing of the underlying dissolve relative to the effect; lower values concentrate the dissolve around the midpoint (100 = same timing as completion). |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied): outgoing / from clip.
- `to` (role `image`, required): incoming / reveal clip, supplied with `--effect-input to=<image>`.
- Output: `rgba8`, dimensions `same` as source; alpha follows the blended clips (premultiplied).

## Presets

- `classic_mosaic`: Balanced mid-transition mosaic with the default pyramid pre-blur. (`completion=50, size=28, scramble=0, blend_mode="Normal", blur=10`)
- `scrambled_blocks`: Large shuffled cells with drifting grid motion. (`completion=50, size=40, scramble=85, scramble_seed=7, shift_drift_x=30, shift_drift_y=-18`)
- `fine_pixelate`: Small pixel cells with light blur and color smoothing. (`completion=50, size=10, blur=6, color_smoothness=8`)
- `prismatic_glass`: Mosaic with the prism chromatic aberration stage enabled. (`completion=50, size=24, prism_enable=true, prism_depth_delta=45, prism_angle_delta=90, prism_weight=75, prism_short_color="#3366ff", prism_mid_color="#33cc66", prism_long_color="#ff4433"`)
- `overlay_mosaic`: Overlay-blended mosaic with a touch of scramble. (`completion=50, blend_mode="Overlay", blend_mix=85, size=32, scramble=20`)
- `soft_shift_gauss`: Gaussian pre-blur with color smoothing and grid drift. (`completion=50, shift_x=40, shift_drift_y=22, color_smoothness=24, blur=25, blur_quality="Gaussian"`)
- `full`: Fully transitioned: exact completion 100 returns the incoming image. (`completion=100`)

## Fuel and determinism

- Two passes. Pass `md_mix` runs a fixed 5-iteration tap loop per pixel (4 channels x 2 nearest input reads = 40 input reads), 2 extra nearest reads for the base blend pixel, and hash lookups; endpoints in the pass skip the loop. Final shader reads 4 pass channels plus at most 2 extra pass taps when prism is enabled, then the shared Color Correct block. No unbounded loops and no blur buffers.
- Lower `blur`/`color_smoothness` to zero and `blur` weights still evaluate the bounded 5-tap loop but with identical offsets; disable `prism_enable` to skip the prism block.
- All randomness comes from explicit `hash1/hash2/noise2/fbm2` seeds plus `time`/`frame`; there is no ambient clock. Endpoints skip the entire effect path.

## Build (SDK 1.8.0)

```powershell
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_mosaic_dissolve' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_mosaic_dissolve' --out 'D:\fx\ninocut-fx-test\wave17\bcc_mosaic_dissolve\plugin.wasm' --no-package --json
```


