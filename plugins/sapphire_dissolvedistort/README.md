# DissolveDistort

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvedistort` (clean-room remake of Boris FX Sapphire 2027 **DissolveDistort**, `S_DissolveDistort`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Slow In** / **Slow Out** (default 0.2 each) reshape progress with a cubic Hermite curve with endpoint slopes `1-slow_in` / `1-slow_out`. **Dissolve Off to Bg** (default) mixes source to `to`; **Dissolve On from Bg** reverses. **Auto Trans** uses `frame/(duration_frames-1)`.
- Early-outs: `p <= 1e-6` returns source; `p >= 1-1e-6` returns `to`.
- At `0 < p < 1` the shader estimates the luminance gradient (green channel, nearest probes at `(x +/- d, y)` and `(x, y +/- d)`) of each clip, where `d = clamp(1 + Smoothness * 0.02 * min(w,h), 1, max(0.1*min(w,h), 1))` pixels. Both gradients are rotated by **Rotate Warp Dir**.
- The outgoing source is sampled at `(x + ox_from, y + oy_from)` with offset `Amplitude * Rel Amp From * sin(pi*p) * 0.06 * min(w,h) * rotated_gradient(to)`; the incoming `to` clip is sampled at `(x + ox_to, y + oy_to)` with `Amplitude * Rel Amp To * sin(pi*p) * 0.06 * min(w,h) * rotated_gradient(source)`. Each offset component is clamped to +/-30% of the min frame dimension. With the default `Rel Amp To = -1` the two clips warp in opposite senses (expand/contract); `+1` warps both the same way.
- The warped source and `to` samples are cross-faded by `p` (premultiplied RGBA). **Wrap X** / **Wrap Y** (default Reflect) select No (clamped sampling plus zero outside image bounds), Tile (repeat) or Reflect (mirror). Sampling is nearest (`filter=0`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1 (Sapphire's documented Dissolve Percent range). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg: transition from source (foreground) to to (background). Dissolve On from Bg: reverse direction, from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1) across the rendered sequence. |
| amplitude | float | 1 | -4..4 | Amplitude - Scales the distortion applied to both clips; negative values turn expansions into contractions and vice versa. |
| rel_amp_from | float | 1 | -4..4 | Rel Amp From - Scales the relative distortion amplitude of the outgoing From/source clip. |
| rel_amp_to | float | -1 | -4..4 | Rel Amp To - Scales the relative distortion amplitude of the incoming To clip (default -1, opposite direction). |
| smoothness | float | 0.25 | 0..4 | Smoothness - Smooths the distortions: increases the gradient probe distance (1 + smoothness x 2% of min frame dimension, capped at 10%) for larger-scale distortion; 0 probes at 1 pixel. |
| rotate_warp_dir | float | 0 | -360..360 | Rotate Warp Dir - Rotates the direction of the distortion, twisting areas of similar brightness instead of only expanding or shrinking them. |
| slow_in | float | 0.2 | 0..1 | Slow In - If positive, causes the transition to start more gradually (cubic Hermite ease with endpoint slope 1 - slow_in). |
| slow_out | float | 0.2 | 0..1 | Slow Out - If positive, causes the transition to end more gradually (cubic Hermite ease with endpoint slope 1 - slow_out). |
| wrap_x | enum | Reflect | No, Tile, Reflect | Wrap X - Horizontal out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Wrap Y - Vertical out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>); required so it can be warped along the gradient of source. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% with default distort warp. |
| half_defaults | 50% with documented defaults (amplitude 1, rel amp from 1, rel amp to -1, smoothness 0.25, slow in/out 0.2). |
| half_swirl | 50% with the warp direction rotated 90 degrees. |
| half_large_scale | 50% larger-scale smoother distortion (Smoothness 1.5, Amplitude 1.5). |
| half_same_dir | 50% where the to clip warps in the same direction as the source (Rel Amp To 1). |
| three_quarter | 75% with default distort warp. |
| reverse_quarter | Reverse direction at 25% (75% to). |
| full | 100%: to only. |

## Caps, approximations and limits

- Single pass, no loops or buffers: at most 16 nearest channel reads per pixel inside the transition (8 single-channel gradient probes + 8 final RGBA reads); exact endpoints do zero work. Suitable for NinoCut 1.8.0 fuel limits.
- Clean-room approximations: the distortion field is the luminance gradient (green channel proxy) of the opposite clip, not Sapphire's unpublished warp field. Warp scale (6% of min frame dimension per unit), sin(pi*p) envelope, 30% offset clamp, Smoothness probe distance and Slow In/Out Hermite curve are NinoCut clean-room choices. Amplitude, Rel Amp From and Rel Amp To are clamped -4..4; Smoothness 0..4; Rotate Warp Dir -360..360 degrees.
- Gradient probes use the clamp wrap mode and absolute pixel coordinates; if `to` has different dimensions than source the gradient probes assume the same nominal pixel grid (typical for transitions of matching size).
- Not implemented: Opacity modes (premultiplied RGBA passes through), adaptive Filter checkbox, Crop Input Parameters, and shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO). The `to` input is required because it cannot be warped when absent. Deterministic f32 arithmetic.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
