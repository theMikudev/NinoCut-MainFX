# DissolveUltraGlow

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolveultraglow` (clean-room remake of Boris FX Sapphire 2027 **DissolveUltraGlow**, `S_DissolveUltraGlow`, category Dissolve Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. Source is the outgoing foreground clip; the required input **`to`** is the incoming second clip (`--effect-input to=shot2.png`).

## Behavior

- **Progress** (Sapphire *Dissolve Percent*) runs **0..1** (default 0). **Dissolve Off to Bg** (default): 0 shows source, 1 shows `to`; **Dissolve On from Bg** reverses. **Auto Trans** (default off) ramps by `frame/(duration_frames-1)`.
- **Exact early-outs**: effective progress `p <= 1e-6` returns source unchanged; `p >= 1 - 1e-6` returns `to` unchanged (even when Show = Threshold). All intermediate passes also skip their taps at the endpoints.
- **Dissolve Speed** (default 3, clamped 1..10) compresses only the clip mix: `pd = clamp((p - 0.5) * speed + 0.5, 0, 1)`. Glows use envelope `env = sin(pi * p)` over the whole transition, so they ramp up and decay to zero at both endpoints.
- **Glow source (pass `dug_prep`)**: source and `to` are sampled at `(x, y)` in the chosen opacity workspace and mixed by `pd`; **Glow From Alpha** `g` interpolates each channel toward the mixed alpha (`mix(rgb, alpha, g)`). With **Atmosphere** + **Apply Pre-Glow**, atmospheric gain is applied before thresholding. Each channel is thresholded independently:
  `thr_c = Threshold + Threshold Add Color_c`, `h_c = clamp(max(c_c - thr_c, 0) / max(1 - thr_c, 0.01), 0, 1)`, then biased by `h_c ^ exp2(-Glow Bias)`.
- **Primary glow** (passes `dug_ph`, `dug_pv`): separable 5-tap Gaussian with taps `-2..2` and weights `[0.0544887, 0.2442013, 0.4026193, 0.2442013, 0.0544887]`. Per-axis sigma is `Glow Width * exp2(Glow Falloff * 0.75) * 0.5 * frame_dimension * Width X/Y * Width Red/Green/Blue`; sigma below 0.05 copies the center tap. Edge Mode Reflect mirrors out-of-bounds taps; Transparent skips them (zero).
- **After-glow** (passes `dug_ah`, `dug_av`): secondary glow built from the primary glow with separable 3-tap `[0.25, 0.5, 0.25]` passes. Sigma uses `After Glow Width * falloff_factor * 0.5 * frame_dimension * After Glow Stretch X/Y * Width Red/Green/Blue`. Setting After Glow Width to 0 skips the passes and disables after-glow.
- **Streaks** (passes `dug_sh`, `dug_sv`): optional 3-tap horizontal/vertical passes over the primary glow with weights `[0.3, 0.4, 0.3]`; tap step is `max(Glow Width, 0.05) * 0.5 * dimension * max(Width X/Y, 0.05) * (0.35 + streak_amount) * 0.6`. The passes are skipped when Horizontal/Vertical Streaks is 0 (the default).
- **Final combine**: `Glow = Brightness * env * ((primary + h_streak + v_streak) * Color + after_glow * After Glow Color)`, optionally modulated by post-glow **Atmosphere**. Atmosphere noise is `fbm2((x/w)*Freq + seed*13.1, (y/h)*Freq + time*Speed*0.35 + seed*7.7, seed+0.37, octaves)` with `octaves = 1 + floor(clamp(Detail,0,1) * 3.99)` (1..4), gain `max(0, 1 + Amp * (Lights * (n - 0.5) + Darks * 0.25))`.
- **Screen-style blend**: each workspace channel combines as `base + glow * (1 - clamp(base, 0, 1))`, clamped 0..1. Emitted alpha is `ga = clamp(max(glow_rgb), 0, 1)`; output alpha is `base_a + ga * (1 - base_a)`.
- **Show Threshold** (enum Show): inside the transition renders the thresholded glow source from `dug_prep` as RGB with alpha 1 instead of the combined result.
- **Edge Detect** (default off): estimates a luminance gradient on the **source** clip using 4 nearest probes at `(x +/- d, y)` and `(x, y +/- d)` with `d = 1 + Edge Smooth * 0.5` pixels, green-weighted Rec.709 luma. Edge mode Transparent treats out-of-frame probes as zero; Reflect mirrors them. `mag = clamp(sqrt(gx^2 + gy^2) - Edge Thin, 0, 1)`; edge RGB = `mag * source workspace RGB`. **Edge Combine**: Screen (default is Edges Only, not Screen), Add, or Edges Only; **Edge Fill** raises alpha to at least `mag` (Edges Only uses alpha 1 when on, else `mag`).
- **Opacity**: **Normal** (default) uses unpremultiplied straight base RGB, combines glow in that space and outputs premultiplied RGB scaled by output alpha. **All Opaque** unpremultiplies, ignores input alpha and outputs alpha 1. **As Premult** uses stored premultiplied RGB/alpha, combines and clamps RGB to output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Manual dissolve ratio (Sapphire Dissolve Percent, documented 0..1). Ignored with Auto Trans. |
| transition_dir | enum | Dissolve Off to Bg | Dissolve Off to Bg, Dissolve On from Bg | Direction of the transition. |
| auto_trans | bool | false | bool | Automatically ramp by layer frame position. |
| dissolve_speed | float | 3 | 1..10 | Compresses the clip cross-fade; glow envelope still spans the full transition. |
| brightness | float | 1.7 | 0..20 | Scales brightness of all glows. |
| color | color | #ffffff | color | Scales primary glow and streak colour. |
| threshold | float | 0.2 | 0..4 | Per-channel highlight threshold (clamped 0..4). |
| threshold_add_color | color | #000000 | color | Per-channel threshold offset (-2..2 per channel, clamped). |
| glow_width | float | 0.371 | 0..2 | Primary glow width / sigma scale. |
| glow_falloff | float | 0.35 | -2..2 | Multiplies glow widths by exp2(falloff * 0.75). |
| glow_bias | float | 0 | -3..3 | Highlight exponent exp2(-bias) (positive grows outskirts). |
| glow_from_alpha | float | 0 | 0..1 | Blend glow source from RGB (0) to alpha (1). |
| width_x, width_y | float | 1, 1 | 0..4 | Horizontal / vertical primary glow width scales. |
| width_red, width_green, width_blue | float | 1, 1, 1 | 0..4 | Per-channel glow width scales. |
| show | enum | Result | Result, Threshold | Result = combined transition; Threshold = thresholded glow source (still early-outs at 0/1). |
| after_glow_width | float | 1.8 | 0..4 | Secondary after-glow width scale; 0 disables. |
| after_glow_color | color | #ffffff | color | Secondary after-glow colour scale. |
| after_glow_stretch_x, after_glow_stretch_y | float | 0.3, 0.1 | 0..4 | Horizontal / vertical after-glow stretch. |
| horizontal_streaks, vertical_streaks | float | 0, 0 | 0..4 | Streak gain (0 disables the 3-tap streak pass). |
| edge_detect | bool | false | bool | Enable source edge detection/combine. |
| edge_combine | enum | Edges Only | Screen, Add, Edges Only | Edge combination mode. |
| edge_smooth | float | 0 | 0..20 | Probe distance = 1 + Edge Smooth * 0.5 px. |
| edge_mode | enum | Transparent | Transparent, Reflect | Out-of-bounds handling for glow taps and edge probes. |
| edge_fill | bool | true | bool | Raise alpha to cover detected edges. |
| edge_thin | float | 0.1 | 0..1 | Subtracted from edge gradient magnitude. |
| atmosphere | bool | false | bool | Enable fbm atmosphere modulation. |
| atmosphere_amp | float | 1 | 0..4 | Atmosphere modulation amplitude. |
| atmosphere_freq | float | 11.6 | 0.1..20 | Atmosphere noise spatial frequency. |
| atmosphere_detail | float | 0.506 | 0..1 | Maps to 1..4 fbm octaves. |
| atmosphere_speed | float | 1 | -10..10 | Cloud evolution speed over time (0 = static). |
| atmosphere_lights | float | 0.5 | 0..4 | Brightness variation of atmosphere. |
| atmosphere_darks | float | 0 | -2..2 | Dark-region offset of atmosphere. |
| atmosphere_seed | float | 0.123 | 0..10 | Deterministic atmosphere seed/offset. |
| apply_pre_glow | bool | false | bool | On: atmosphere modulates source before thresholding; Off: modulates computed glow. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha handling mode. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming second/background clip; its highlights contribute to the glow source as the dissolve advances. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter | 25% default glow dissolve. |
| half_defaults | 50% with documented defaults. |
| half_after_glow_wide | 50% wide warm secondary after-glow. |
| half_anamorphic_streaks | 50% horizontal-anamorphic glow with horizontal/vertical streaks. |
| half_atmosphere | 50% dusty post-glow atmosphere modulation. |
| half_edges | 50% glow with source edge detection screened in. |
| half_alpha_glow | 50% cool glow extracted from alpha. |
| half_threshold_preview | 50% Show = Threshold preview. |
| three_quarter | 75% default glow dissolve. |
| reverse_half | Reverse direction at 50%. |
| full | 100%: `to` only. |

## Caps, approximations and limits

- **Passes**: 7 named `rgba32f` passes + final shader (the SDK maximum of 8 passes including shader). Bounded taps: prep reads 8 nearest channel values from source/`to`; primary glow is 5 + 5 taps per channel (3 channels); after-glow is 3 + 3 taps per channel; each streak pass is 3 taps per channel; final reads 8 base channels, up to 6 pass center channels, and at most 12 source channels for edge probes.
- **Fuel optimizations**: all passes are inactive (zero taps) at exact endpoints; after-glow passes are skipped when After Glow Width is 0; streak passes are skipped when their streak parameter is 0 (both default 0); final atmosphere fbm uses 1..4 octaves. Written for NinoCut 1.8.0 fuel limits.
- **Clean-room approximations**: Sapphire documents controls/defaults but not internal kernels. This remake uses 5-tap Gaussian + 3-tap box kernels, explicit sigma formulas above, geometric clamping of `env = sin(pi*p)` over the full transition, screen-style combination, source-only luminance-gradient edge detection, and 4-octave capped fbm atmosphere. Clamps: Dissolve Speed 1..10, Brightness 0..20, Threshold 0..4, threshold-add components -2..2, Glow Width 0..2, Falloff -2..2, Bias -3..3, Glow From Alpha 0..1, widths 0..4, After Glow Width 0..4, stretches 0..4, streaks 0..4, Edge Smooth 0..20, Edge Thin 0..1, Atmosphere Amp/Lights 0..4, Freq 0.1..20, Detail 0..1, Speed -10..10, Darks -2..2, Seed 0..10.
- **Omitted controls**: host-only UI toggle "Show Glow Width" (on-screen widget, no pixel effect) is not exposed. Shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking, OCIO) are not implemented. Show Threshold still returns the plain source/`to` at exact progress 0/1 because exact endpoint early-outs take precedence. Edge probes read the stored source RGB (not alpha-unpremultiplied for As Premult/Normal; identical for opaque frames).

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
