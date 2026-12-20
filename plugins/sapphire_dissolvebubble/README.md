# DissolveBubble

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvebubble` (clean-room remake of Boris FX Sapphire 2027 **DissolveBubble**, `S_DissolveBubble`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** runs **0..1**. **Slow In** and **Slow Out** (default 0.5 each) reshape progress with a cubic Hermite curve with endpoint slopes `1-slow_in` / `1-slow_out`, so 0 stays 0 and 1 stays 1. **Dissolve Off to Bg** (default) mixes source to `to`; **Dissolve On from Bg** reverses direction. **Auto Trans** uses `frame/(duration_frames-1)`.
- Early-outs: `p <= 1e-6` returns the source unchanged; `p >= 1-1e-6` returns `to` unchanged.
- At `0 < p < 1` two fractal value-noise fields (`fbm2`, offset domains) define a bubble warping vector. Coordinates are `(x/width)*Frequency` and `(y/height)*Frequency*Frequency Rel Y`; **Octaves** is clamped to 1..4 in the shader (docs 1..10) and **Seed** offsets both fields.
- Both clips are sampled at `(x + n1*warp, y + n2*warp)` with `warp = Amplitude * Rel Amp * sin(pi*p) * 0.05 * min(width, height)`: the outgoing source uses `Rel Amp2 = 1` weight (Amplitude) and the incoming `to` clip uses `Amplitude * Rel Amp2` (default -1, opposite direction). The `sin(pi*p)` envelope makes the warp zero at both exact ends while the cross-fade factor is `p`.
- **Wrap X** / **Wrap Y** (default Reflect) control out-of-bounds access per axis: **No** samples clamped at the border and outputs transparent/zero outside the image bounds, **Tile** repeats (`mod`), **Reflect** mirrors. Sampling is always nearest (`filter=0`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Progress (Dissolve Percent) - Transition ratio 0..1 (Sapphire's documented Dissolve Percent range). Dissolve Off to Bg: 0 = source, 1 = to. Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Transition Dir - Dissolve Off to Bg: transition from source (foreground) to to (background). Dissolve On from Bg: reverse direction, from to to source. |
| auto_trans | bool | false | bool | Auto Trans - Off: drive the transition with Progress. On: compute progress automatically from frame/(duration_frames-1) across the rendered sequence. |
| frequency | float | 8 | 0.01..64 | Frequency - Frequency of the bubble warping pattern; increase for smaller bubbles, decrease for larger. |
| frequency_rel_y | float | 1 | 0.01..16 | Frequency Rel Y - Relative vertical frequency of the bubbles; decrease for taller bubbles, increase for wider ones. |
| octaves | int | 1 | 1..10 | Octaves - Number of summed noise octaves. Sapphire range 1..10; NinoCut caps the effective octave count at 4 for fuel safety. |
| seed | float | 0.23 | 0..1000 | Seed - Seed for the deterministic bubble noise. |
| amplitude | float | 1 | -4..4 | Amplitude - Scales the amount of warping distortion (clean-room radius: 5% of the min frame dimension per unit at mid-transition). |
| rel_amp2 | float | -1 | -4..4 | Rel Amp2 - Relative amplitude of the second (to) clip's warping. Negative (default -1) warps it in the opposite direction; positive warps it from the other side. |
| slow_in | float | 0.5 | 0..1 | Slow In - If positive, causes the transition to start more gradually (cubic Hermite ease with endpoint slope 1 - slow_in). |
| slow_out | float | 0.5 | 0..1 | Slow Out - If positive, causes the transition to end more gradually (cubic Hermite ease with endpoint slope 1 - slow_out). |
| wrap_x | enum | Reflect | No, Tile, Reflect | Wrap X - Horizontal out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Wrap Y - Vertical out-of-bounds access: No = transparent/zero beyond the border, Tile = repeat, Reflect = mirrored repeat. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip (--effect-input to=<image>) that is warped into place as Progress advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% with default bubble warp. |
| half_defaults | 50% with the documented default settings (frequency 8, amplitude 1, rel amp2 -1, slow in/out 0.5). |
| half_large_bubbles | 50% larger bubbles with 3 octaves and stronger warp. |
| half_tall | 50% vertically stretched bubbles (Frequency Rel Y 2). |
| half_linear_timing | 50% without slow in/out easing. |
| three_quarter | 75% with default warp. |
| reverse_quarter | Reverse direction at 25% (75% to). |
| full | 100%: to only. |

## Caps, approximations and limits

- Single pass, no loops over pixels/taps: 8 nearest channel reads per pixel plus 2 `fbm2` calls (each capped at 4 octaves). Early-outs at the exact endpoints do zero work. Suitable for NinoCut 1.8.0 fuel limits.
- Clean-room approximations: the bubble field is plain two-channel fbm value noise (not Sapphire's proprietary bubble-warp function); warp radius scale (5% of min frame dimension per unit at mid-transition) and the sin(pi*p) warp envelope are NinoCut choices. Octaves above 4 are silently clamped for fuel safety; Frequency clamped 0.01..64, Frequency Rel Y 0.01..16, Amplitude and Rel Amp2 -4..4.
- Not implemented: the **Filter** adaptive-resampling checkbox (nearest resampling only), **Crop Input Parameters**, **Opacity** modes (inputs are processed as premultiplied RGBA and output stays premultiplied), and the shared Sapphire controls (Load/Save Preset, Mocha mask/tracking, motion blur, OCIO).
- The `to` input is required (the documented background input can be absent in Sapphire, where it cannot be warped); NinoCut always warps and cross-fades an explicit `to` image.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
