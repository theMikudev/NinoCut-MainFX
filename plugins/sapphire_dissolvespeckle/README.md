# DissolveSpeckle

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvespeckle` (clean-room remake of Boris FX Sapphire 2027 **DissolveSpeckle**, `S_DissolveSpeckle`, category Dissolve Transitions). Output is `rgba8`, same dimensions. Source is the outgoing foreground clip; the required input **`to`** is the incoming second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** (Sapphire *Dissolve Percent*) runs **0..1** (default 0). **Dissolve Off to Bg** (default): 0 shows source, 1 shows `to`; **Dissolve On from Bg** reverses. **Auto Trans** (default off) ramps by `frame/(duration_frames-1)`.
- **Exact early-outs**: effective progress `p <= 1e-6` returns source unchanged; `p >= 1 - 1e-6` returns `to` unchanged.
- At intermediate progress the shader builds a procedural speckle field `n` in [0,1] as a normalized sum of value-noise octaves:
  - `u = ((x + 0.5) / width) * Frequency + Seed * 13.17`, `v = ((y + 0.5) / height) * Frequency * Frequency Rel Y + Seed * 7.31`;
  - octave `i` evaluates `noise2(u * 2^i, v * 2^i, Seed + i * 11.37 + 0.5)` with amplitude `0.5^i`; **Octaves** is clamped to 1..10 (bounded 10-iteration loop).
- **Thresholding**: threshold `T = 1 - p`, so as progress grows more speckles switch to `to`. **Edge Softness** `s` (0..1) sets half-band `h = 0.25 * s`: when `h <= 1e-6` the mask is a hard test `n >= T`; otherwise `mask = smoothstep(T - h, T + h, n)`. The two clips are then blended with that mask.
- **Opacity**: **Normal** (default) and **All Opaque** unpremultiply both clips, blend straight RGBA, and output premultiplied RGBA (`rgb = blended_straight * blended_alpha`); All Opaque ignores input alpha and outputs alpha 1. **As Premult** blends the stored premultiplied RGB and alpha directly and clamps output RGB to alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, documented 0..1). Ignored when Auto Trans is on. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position instead of Progress. |
| frequency | float | 40 | 0.01..200 | Horizontal speckle frequency across the frame width; higher gives smaller speckles. |
| frequency_rel_y | float | 1 | 0.01..16 | Relative vertical frequency; higher gives wider, lower gives taller speckles. |
| octaves | int | 1 | 1..10 | Summed noise octaves (frequency x2, amplitude x0.5 per octave); 1 is smooth, higher approaches fractal 1/f noise. |
| seed | float | 0.23 | 0..1000 | Deterministic noise seed. |
| edge_softness | float | 0 | 0..1 | Width of transition edges; 0 = hard cutoff, larger = broader smoothstep threshold band (+/-0.25 x value). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | All Opaque ignores alpha; Normal works in straight RGBA and outputs premultiplied RGBA; As Premult processes stored premultiplied RGBA. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming second/background clip revealed through the speckle pattern. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% speckle dissolve with smooth noise. |
| half_defaults | 50% with documented defaults (Frequency 40, Octaves 1, Seed 0.23). |
| half_soft | 50% with soft transition edges (Edge Softness 0.35). |
| half_fractal | 50% four-octave fractal speckles at frequency 24. |
| half_large_speckles | 50% larger low-frequency speckles (Frequency 9, Rel Y 1.4, softness 0.2). |
| three_quarter | 75% speckle dissolve. |
| reverse_half | Reverse direction at 50%. |
| full | 100%: `to` only. |

## Caps, approximations and limits

- Single pass, no spatial sampling loops or passes. Interior pixels evaluate at most 10 `noise2` calls plus 8 nearest channel reads from source/`to`; exact endpoints do zero input reads and no noise. Suitable for NinoCut 1.8.0 fuel limits.
- Clean-room approximation: Sapphire documents controls and defaults but not its noise implementation. This plugin uses normalized fbm value noise (`noise2`), a linear `T = 1 - p` threshold sweep, and a linear `h = 0.25*Edge Softness` cutoff band. Frequency clamps to 0.01..200, Frequency Rel Y to 0.01..16, Octaves to 1..10, Seed 0..1000 and Edge Softness 0..1. Coverage versus progress is statistical (noise-valued), not an exact percentile match.
- Not implemented: shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, OCIO). The open-source research summary marks internal operation undocumented; all formulas above are clean-room choices.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
