# BCC+ Kelvin

NinoCut MainFX effect `com.themikudev.mainfx.bcc_kelvin` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Kelvin** (BCC Color and Tone). Built only from public documentation and research notes; no Boris FX code, binaries or presets were used.

## Behavior

Adjusts standardized color temperature in degrees Kelvin. As the documentation explains, the color temperature is the difference between the **Destination Kelvin** and **Source Kelvin** parameters: Source 3200 K and Destination 6500 K turns the image blue (matching tungsten-balanced film used in daylight); Destination lower than Source turns it warmer/redder. The Color Group also provides Opacity, highlight preservation and Exposure Compensation, and the Grad Group optionally limits where the adjustment applies via a corner-pinnable graduated mask with ND darkening.

### Documented controls

Public Continuum docs list **View** (Output, Grad), **Color Group** — Destination Kelvin, Source Kelvin, Opacity, Preserve Highlights, Exposure Compensation; **Grad Group** — Enable, ND Brightness, Type (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), Size, Angle, Corner Pin (Upper-Left, Upper-Right, Lower-Right, Lower-Left); **Mix with Original**; **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled). Numeric defaults/ranges are not published; values below are clean-room choices.

### Clean-room formulas and defaults

1. **Input**: straight RGB = premultiplied RGB / alpha (0 when alpha = 0), clamped 0..1; source Rec.709 luma `L`.
2. **Kelvin to RGB** (1000..40000 K): each Kelvin value is converted to an approximate blackbody RGB in 0..1 using a Tanner Helland-style fit:
   - `t = K/100`;
   - red = 255 when `t <= 66`, else `329.698727446 * (t - 60)^-0.1332047592` (÷255);
   - green = `99.4708025861 * ln(t) - 161.1195681661` when `t <= 66`, else `288.1221695283 * (t - 60)^-0.0755148492` (÷255);
   - blue = 0 when `K <= 1900`, `138.5177312231 * ln(t - 10) - 305.0447927307` for 1900 < K < 6600, and 255 when `K >= 6600` (÷255); each clamped 0..1 with a 0.05 floor before division.
3. **Temperature gains** (defaults Source 6500 K, Destination 6500 K = neutral): `gain_c = bb_c(Destination) / bb_c(Source)` for R, G, B. Gains are normalized by their Rec.709 luma `0.2126gR + 0.7152gG + 0.0722gB` so overall brightness is preserved. Destination > Source gives lower red and higher blue (cooler); Destination < Source gives higher red and lower blue (warmer).
4. **Exposure Compensation** (-4..+4 stops, default 0): filtered color `clamp(rgb * gain * 2^EV, 0, 1)`.
5. **Preserve Highlights** (default on): `prot = smoothstep(0.65, 1.0, L)`; filtered color is blended back toward the original by `prot` so white areas stay white.
6. **Opacity** (0..100%, default 100): filters with weight `Opacity/100 * gradMask`; 100 = full adjustment inside the grad.
7. **Grad Group** (disabled by default): when **Enable** is on and **Size** > 0, the normalized pixel is mapped into the corner-pin quad (default identity UL (0,0), UR (1,0), LR (1,1), LL (0,1)) by inverting the bilinear map with 5 fixed Newton steps (singular Jacobian steps skipped), clamped to 0..1. Pixel offsets from quad center are un-rotated by **Angle** (-180..180°, positive clockwise in physical pixel space). **Type** selects `gp`: Top-to-bottom `ny`; Bottom-to-top `1-ny`; Left-to-right `nx`; Right-to-left `1-nx`; Horizontal Strip `2*abs(ny-0.5)`; Vertical Strip `2*abs(nx-0.5)`. With `d = Size/100`, `gradMask = 1 - smoothstep(0, 1, clamp((gp - (1-d))/d, 0, 1))`: full filter for `gp <= 1-d`, fading to original across the last `d` of the grad region. Size 0 with Enable on yields no effect. **ND Brightness** (0..4 stops, default 0) darkens the filtered color: `filtered *= 2^(-ND * gradMask)`.
8. **Mix with Original** (0..100%, default 0): `final = mix(grad_result, source, Mix/100)`; 100 = original.
9. **View = Grad**: diagnostic horizontal ramp `u = (x+0.5)/width` from neutral white (left) to the full adjusted white `clamp(gain * 2^EV, 0, 1)` (right); the grad mask is ignored, Mix with Original still applies, alpha is preserved.
10. **Neutral early-out**: in Output view, no work is done when Destination equals Source, Opacity is 0, Mix is 100, or Enable is on with Size 0. Alpha is never modified; the result is re-premultiplied.

`gpu_rendering` is accepted for parity only and never changes output. Mocha/Pixel Chooser masks, Compare Mode and host-level controls are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Grad | Normal result or temperature diagnostic ramp. |
| destination_kelvin | float | 6500 | 1000..40000 K | Destination color temperature. |
| source_kelvin | float | 6500 | 1000..40000 K | Source color temperature. |
| opacity | float | 100 | 0..100 % | Opacity of the temperature adjustment. |
| preserve_highlights | bool | true | bool | Protect luma 0.65..1.0 / white areas. |
| exposure_compensation | float | 0 | -4..4 stops | Gain of 2^EV on the filtered color. |
| grad_enable | bool | false | bool | Turns the graduated region on/off. |
| nd_brightness | float | 0 | 0..4 stops | ND darkening of the filtered portion (2^-ND). |
| grad_type | enum | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Grad direction or strip. |
| grad_size | float | 50 | 0..100 % | Size of the grad transition; 0 = no effect with Enable on. |
| grad_angle | float | 0 | -180..180 deg | Rotates the grad around the quad center (positive clockwise). |
| upper_left / upper_right / lower_right / lower_left | vec2 | (0,0) / (1,0) / (1,1) / (0,1) | normalized | Corner-pin quad. |
| mix_with_original | float | 0 | 0..100 % | 0 = full effect, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

## Alpha

Straight RGB is recovered by unpremultiplying, processed, clamped and re-premultiplied by the untouched alpha. Transparent pixels stay transparent black.

## Performance and limits

Single shader pass, zero texture taps. The base path is closed-form (three blackbody triples via log/pow); enabling the grad adds at most 5 fixed Newton iterations per pixel plus trig, independent of resolution. Deterministic, non-temporal, RGBA8 output at source dimensions.

## Approximations

- Blackbody colors use a public Tanner Helland-style fit rather than measured CIE/Planckian data or Continuum's internal LUT; Source/Destination ratio + luma normalization is a clean-room model of the documented behavior and is not pixel-identical to Boris FX Continuum.
- Highlight protection, exposure response, the 0.05 blackbody floor and the grad/ND mask semantics are clean-room choices. Grad view shows the neutral-to-adjustment ramp rather than the spatial grad mask.
- `gpu_rendering` has no visual effect in NinoCut.

## Presets

- `neutral_6500` — Source and Destination 6500 K (no change).
- `warm_3200` — Destination 3200 K from 6500 K.
- `cool_9000` — Destination 9000 K from 6500 K.
- `tungsten_to_daylight` — Source 3200 K → Destination 6500 K (documented blue example).
- `daylight_to_tungsten` — Source 6500 K → Destination 3200 K (warm).
- `soft_warm_4800` — Destination 4800 K, Opacity 70, +0.1 EV.
- `gradient_cool_top` — Grad enabled, 8500 K, ND 0.3, Top-to-bottom, Size 60.
- `gradient_warm_strip` — Grad enabled, 3600 K, ND 0.2, Horizontal Strip, Size 70.
- `corner_pin_warm` — Grad enabled, 4000 K, skewed corner pin, ND 0.35, Size 80.
- `rotated_cool` — Grad enabled, 8500 K, Left-to-right, Size 55, Angle 25.
- `half_mix_cool` — 9000 K with Mix with Original 50.
- `gradient_view` — View = Grad diagnostic ramp for 9000 K.

## Build

`Build.exe --dir plugins\bcc_kelvin --check --json` then `Build.exe --dir plugins\bcc_kelvin --out <path>\plugin.wasm --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
