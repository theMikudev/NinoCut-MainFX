---
name: mainfx-sapphire-zebrafycolor
description: mainfx-sapphire-zebrafycolor usage notes for the NinoCut MainFX suite.
---

# ZebrafyColor

Use `com.themikudev.mainfx.sapphire_zebrafycolor` (ZebrafyColor, clean-room remake of Sapphire 2027 Other Stylize) to turn source luminance into color-striped sinusoidal zebra bands.

- Core per channel c in R,G,B: `s_c = 0.5 + 0.5*sin(2*pi*((frequency*L + phase_start + phase_speed*time)*freq_c + phase_c))`, where `L` is Rec.709 luma of the (optionally Source Blur-softened) source. Defaults `freq_red/green/blue` = 1 / 1.1 / 1.2 produce colored stripes.
- `frequency` (0.01..64, default 3): base cycles per unit luminance; higher = finer stripes.
- `phase_start` (cycles, default 0) shifts all channels; `phase_red/green/blue` shift one channel; `phase_speed` (cycles/s, default 0) animates flow over time.
- `source_blur` (px, default 0.088): 4-tap box softening before luminance is read; raise (1..3) for calmer edges.
- `brightness` (default 1), `color` (default #ffffff, channel multiplier), `offset` (-8..2, default 0, flat gray add) trim the result: `s_c * factor * brightness * color_c + offset`.
- `saturation` (0..10, default 1): scales color around Rec.709 luma; 0 makes a monochrome zebra, >1 intensifies hues.
- `scale_by_source` (0..1, default 0) blends in `factor = clamp(L * scale_by_src_amp, 0, 1)`; `scale_by_src_amp` (default 1) >1 lets mid-grays keep full brightness.
- `mix_with_source` (0..1, default 0): 0 = full effect, 1 = original source.
- `opacity`: Normal (default, straight processing, alpha copied), All Opaque (ignore alpha, output alpha 1), As Premult (process stored premultiplied RGB).
- Optional mask: declare input `mask` via `--effect-input mask=mask.png`; when supplied, white mask = effect result, black = source. `mask_use` Luma/Alpha, `blur_mask` (default 0.05), `invert_mask`.

Presets: `classic_color_zebra`, `rainbow_ripple`, `pastel_soft`, `neon_flow`, `solar_gold`, `subtle_overlay`, `mono_from_color`, `masked_color`. Mocha/host preset controls are not implemented; source_blur/blur_mask cap 100 px, per-channel freq cap 8, brightness cap 100, amp cap 16. Output RGBA8 premultiplied, same dimensions.

Clean-room approximation: exact vendor phase formula is undocumented; per-channel phase = base phase × channel frequency + channel phase, saturation around luma, 4-tap box blurs. One pass, no loops; fuel is minimal (4 base reads; +16 blur, +4/20 mask).
