# DissolveStatic

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvestatic` (clean-room remake of Boris FX Sapphire 2027 **DissolveStatic**, `S_DissolveStatic`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the outgoing foreground clip; the required input **`to`** is the incoming second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** (Sapphire *Dissolve Percent*) runs **0..1** (default 0). With **Dissolve Off to Bg** (default), 0 shows source and 1 shows `to`; **Dissolve On from Bg** reverses the endpoints (0 shows `to`, 1 shows source).
- **Exact early-outs**: effective progress `p <= 1e-6` returns the source unchanged; `p >= 1 - 1e-6` returns `to` unchanged. No hashing or input lookups are needed at the endpoints.
- **Auto Trans** (default off): when on, progress is ignored and the raw ramp is `frame / (duration_frames - 1)` (clamped 0..1); a single-frame render stays at 0.
- At intermediate progress the shader evaluates a deterministic per-pixel static value `n = hash3(x + 0.5, y + 0.5, (floor(frame) + 1) * 7.31 + 3.17)` in [0,1). Pixels with `n < p` show `to`; all other pixels keep source RGBA. The pattern changes every frame, producing a TV-static style randomized pixel dissolve, and is deterministic for a given frame and resolution.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, documented 0..1). Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position instead of Progress. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming second/background clip revealed by the static pattern. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% static. |
| half | 50% static. |
| three_quarter | 75% static. |
| full | 100%: `to` only. |
| reverse_half | Reverse direction at 50%. |
| on_from_bg_quarter | Reverse direction at 25% (75% `to`). |
| auto | Automatic ramp by layer frame position. |

## Caps, approximations and limits

- Single pass, no loops or buffers. Inside the transition each pixel performs one `hash3` evaluation and, only when selected, at most 4 nearest channel reads from `to`; exact endpoints perform zero lookups. Suitable for NinoCut 1.8.0 fuel limits.
- Sapphire documents only the three controls above and does not publish its internal static generator. This is a clean-room hash3 white-noise approximation: selection is binary per pixel (no soft edge), the pattern is re-seeded by frame index, and the active pixel fraction follows progress linearly. The observed field changes with resolution, as the public documentation warns.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, OCIO color management). No opacity popup is documented for this effect, so stored premultiplied RGBA is passed through unchanged.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
