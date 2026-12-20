# Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolve` (clean-room remake of Boris FX Sapphire 2027 **Dissolve**, `S_Dissolve`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the outgoing foreground clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** is the Sapphire *Dissolve Percent* control, range **0..1** (default 0). With **Dissolve Off to Bg** (default), 0 shows source and 1 shows `to`; intermediate values are a premultiplied linear cross-fade `mix(source, to, p)`. **Dissolve On from Bg** reverses the transition (0 shows `to`, 1 shows source).
- **Auto Trans** (default off): when on, progress is ignored and the raw ramp is `frame / (duration_frames - 1)` (clamped 0..1) across the rendered sequence; a single-frame render stays at 0. This approximates Sapphire's automatic first-to-last-frame transition.
- **Dissolve Speed** (default 1, range 1..10): multiplies the raw ramp before clamping, `p = clamp(raw * speed, 0, 1)`; higher values finish earlier and make the dissolve snappier.
- **Slow In / Slow Out** (defaults 0.2, range 0..1): shape the transition ratio with a monotone cubic Hermite curve `h(p)` having endpoint slopes `1 - slow_in` at 0 and `1 - slow_out` at 1. Zero gives a linear dissolve; 1 gives a zero-slope (soft) start or end. Endpoints stay exactly 0 and 1.
- **Early-outs**: effective mask 0 returns the source unchanged; mask 1 returns `to` unchanged.
- Sapphire's shared Mocha mask/tracking, OCIO color management, Load/Save Preset and motion-blur framework controls are host-side features and are not implemented. The researched Dissolve table lists no separate Opacity popup, so none is exposed.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, 0..1). Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position instead of Progress. |
| dissolve_speed | float | 1 | 1..10 (x) | Compresses the ramp; 10 gives a snappy, cut-like dissolve. |
| slow_in | float | 0.2 | 0..1 | Gradually slows the start of the ratio curve. |
| slow_out | float | 0.2 | 0..1 | Gradually slows the end of the ratio curve. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Background / second clip revealed by the dissolve. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% dissolve, default easing. |
| half | 50% cross-fade. |
| three_quarter | 75% dissolve. |
| full | 100%: `to` only. |
| linear_half | 50% with Slow In/Out 0 (linear). |
| snappy_half | Speed 2 with linear easing at progress 0.25 (50% ratio). |
| on_from_bg_quarter | Reverse direction at progress 0.25 (75% `to`). |

## Documented approximations

- Sapphire documents controls/defaults but not internal formulas. The Hermite Slow In/Out curve, the exact speed multiplier behavior in manual mode, and the frame-position Auto Trans mapping are clean-room NinoCut choices.
- The parameter table lists Dissolve Percent as "Default: 0, Range: 0 to 1" while prose mentions animating "from 0 to 100"; NinoCut follows the documented 0..1 range as instructed.
- Single pass, no sampling loops; at most 8 nearest input taps per pixel during the transition.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
