# CC Scatterize

NinoCut MainFX effect `com.themikudev.mainfx.cc_scatterize`, clean-room remake of After Effects 27.0.1 -> Simulation -> CC Scatterize (Cycore CC effect bundled as part of CycoreFX HD; catalog `fx-native-cc-scatterize`). Output is `rgba8`, same dimensions, premultiplied RGBA.

CC Scatterize creates an exploding or dispersing effect by scattering every pixel of the source layer away from its original position (for example making a logo scatter into a cloud of dust, or a dust cloud collect into a logo). Amount moves pixels farther from their original positions in all directions and negative values scatter in the opposite direction; Right Twist and Left Twist twist the pixels by any number of degrees and revolutions in either positive or negative direction; Transfer Mode selects how scattered pixels combine with the source (Composite, Screen, Add, Alpha Add). Adobe and Cycore document these controls and their qualitative behavior but not numeric defaults, ranges, randomization, filtering or alpha formulas. Everything numeric below is the explicit clean-room NinoCut definition.

## Inputs

None (uses `source` only).

## Formula (explicit NinoCut definition)

The effect is a single-shader, deterministic, forward-looking "dust scatter" evaluated per output pixel `q = (x, y)` as a capped 5-tap bilinear gather:

1. **Controls:** `A = clamp(amount, -200, 200)` pixels; net twist `tw = radians(clamp(right_twist, -3600, 3600) - clamp(left_twist, -3600, 3600))`. Positive Right Twist rotates scatter directions clockwise in screen coordinates (x right, y down), positive Left Twist rotates counter-clockwise; either may be negative, and full 360-degree revolutions are accepted (rotation is periodic). `thin = clamp(|A| / 80, 0, 0.75)`.
2. **Five scatter candidates** `k = 0..4` (fixed loop, five bilinear taps per pixel). For each `k`:
   - `h1 = hash3(x*0.917 + 1.3 + k*17.31, y*0.613 + 7.7 + k*9.13, 3.7 + k*5.37)`,
   - `h2 = hash3(x*0.713 + 5.9 + k*11.73, y*0.823 + 2.3 + k*6.31, 11.1 + k*7.91)`, both in `[0, 1)`.
   - Radius fraction `rr = sqrt(h1)` (uniform disk distribution) and angle `theta = h2 * 2*pi + tw`.
   - Displacement `dx = A * rr * cos(theta)`, `dy = A * rr * sin(theta)`; source lookup coordinate `(x + dx, y + dy)` sampled bilinearly with clamp wrap.
   - Dust weight `w_k = 1 - thin * rr`.
3. **Scattered layer `S`:** sum of the five weighted premultiplied source samples divided by the fixed tap count 5: `S = (1/5) * sum_k w_k * source(x + dx_k, y + dy_k)`, clamped to `[0, 1]`. Because the denominator stays 5 while `w_k` drops from 1 to `1 - 0.75 = 0.25` for the farthest candidates, the scattered layer becomes progressively more transparent (dust/holes) as `|A|` grows: at `A = 0` all `w_k = 1`, all offsets are zero and `S` equals the source exactly (identity); at `|A| >= 80` px the layer keeps roughly 40-60% of the source alpha depending on the radius samples, allowing the source to show through in Composite or adding a sparse particle glow in Screen/Add.
4. **Amount sign:** `A` multiplies every displacement vector directly, so a negative Amount produces the exact point-reflected (opposite-direction) displacement field of the same magnitude; `thin` uses `|A|` so thinning is unchanged. For example `-25` scatters in the opposite direction of `+25` (the "dust collecting into a logo" direction when the same field is reversed).
5. **Twist:** `tw` is added to every candidate angle, rotating the whole scatter displacement field around each output pixel's origin. At 360 degrees the result repeats (one revolution); Right Twist 360 and Left Twist 360 produce opposite rotations. Twist has no visible effect when Amount is 0 (offsets are zero).
6. **Transfer Mode compositing with the original source `O = source(x, y)` (premultiplied RGBA):**
   - **Composite (default):** scattered layer alpha-composited (Normal) over the source: `out = S + O*(1 - S_a)`, `out_a = S_a + O_a*(1 - S_a)`. At Amount 0 on opaque footage this is exact identity; as Amount grows, transparent gaps in the scattered layer reveal the original source beneath.
   - **Screen:** `out_c = S_c + O_c - S_c*O_c`, `out_a = S_a + O_a - S_a*O_a` (premultiplied screen).
   - **Add:** `out_c = S_c + O_c`, `out_a = S_a + O_a`, clamped to `[0, 1]`.
   - **Alpha Add:** additive alpha-clamped color: `out_a = clamp(S_a + O_a, 0, 1)`, `out_c = min(S_c + O_c, out_a)`; for opaque sources it matches Add, while on transparent layers RGB never exceeds the summed alpha.
   Final premultiplied RGB is clamped to `[0, out_a]` and `out_a` to `[0, 1]`.

## Alpha, color, and edge handling

- Source sampling is bilinear on premultiplied RGBA with clamp wrap (coordinates outside the frame clamp to edge pixels), so transparent pixels contribute no unpremultiplied color. The effect never unpremultiplies, keeping scattered color premultiplied and consistent.
- The scattered layer's alpha is the weighted average of sampled source alphas; the dust thinning (`w_k = 1 - thin * rr`) reduces alpha and RGB together, preserving premultiplication. Transfer modes composite in premultiplied space and the final RGB is clamped to the output alpha.
- All hashes are deterministic functions of `(x, y, k)` only: there is no clock, frame or ambient randomness, so the scatter pattern is static over time unless Amount/Twist parameters are animated with keyframes. Native AE motion-blur support and 32-bpc output are not reproduced (NinoCut output is RGBA8, same dimensions).

## Clean-room defaults and approximations vs After Effects

Adobe/Cycore documents only the four controls and their qualitative behavior; numeric defaults, ranges, randomization, filtering and compositing formulas are not published. Chosen clean-room defaults: Amount 25 px (-200..200), Right Twist 0 degrees, Left Twist 0 degrees (-3600..3600 each, up to 10 revolutions), Transfer Mode Composite. Presets are clean-room looks.

Approximations and caps:

- **Algorithm:** AE scatters the actual source pixels into a displaced cloud; NinoCut approximates forward pixel scattering with a deterministic 5-tap inverse-gather over a uniform disk plus radius-dependent dust thinning. This produces the documented dispersing/exploding dust character (including opposite-direction negative Amount and twisted scatter fields) while staying closed-form and fuel-bounded.
- **Twist:** Right/Left Twist is modelled as a rotation of each pixel's scatter-direction vector about its origin; it is periodic in 360 degrees and neutral at Amount 0. AE does not document its twist formula.
- **Thinning:** the `1 - thin * rr` weight and the `|A|/80` thinning ramp (capped at 0.75) are a clean-room way to create dust gaps/transparency as Amount grows; at Amount 0 the effect is exact identity in Composite mode. Other transfer modes still apply their blend to the scattered layer at Amount 0 (for example Screen at Amount 0 screens the source with itself).
- **Transfer modes:** Composite = scattered over source, Screen = premultiplied screen, Add = channel-wise additive clamp, Alpha Add = additive color clamped to additive alpha; AE does not document these formulas or alpha handling.
- **Sampling/edges:** fixed 5 bilinear taps, clamp-to-edge wrap, no motion blur, no separate 16/32-bpc path, no random seed control (pattern is fixed per pixel and animated only through Amount/Twist keyframes).
- **Fuel:** one shader, single loop of 5 bilinear taps (20 bilinear channel reads) plus one nearest source read per pixel — about 6 tap positions per pixel, well inside the 200M/frame fuel budget and independent of Amount/Twist magnitude.

## Parameters

```
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 25 | -200..200 (px) | Scattering distance. Positive scatters in all directions away from the original position; negative negates every displacement (opposite direction). 0 is exact identity for Composite. |
| right_twist | float | 0 | -3600..3600 (degrees) | Clockwise twist of the scatter direction (up to 10 revolutions; negative reverses). Net twist = right_twist - left_twist. |
| left_twist | float | 0 | -3600..3600 (degrees) | Counter-clockwise twist of the scatter direction (up to 10 revolutions; negative reverses). Subtracted from right_twist. |
| transfer_mode | enum | "Composite" | Composite, Screen, Add, Alpha Add | Composite method for the scattered pixels over the source layer. |
```

## Presets

| Preset | Description |
| --- | --- |
| `light_dust` | Fine pixel dust at low displacement: Amount 6 px, twists 0, Composite. |
| `explode` | Wide explosive scatter with a slight clockwise twist: Amount 40 px, Right Twist 20 degrees. |
| `right_vortex` | Full clockwise revolution of the scatter field: Amount 25 px, Right Twist 360 degrees. |
| `left_vortex` | Full counter-clockwise revolution: Amount 25 px, Left Twist 360 degrees. |
| `reverse_collect` | Negative Amount scatters in the opposite direction: Amount -25 px. |
| `screen_dust` | Scattered dust screened over the source: Amount 18 px, Right Twist 15 degrees, Screen. |
| `glow_add` | Additive scattered particles with counter-clockwise twist: Amount 30 px, Left Twist 45 degrees, Add. |
| `alpha_add_cloud` | Additive alpha-clamped dust cloud: Amount 30 px, Alpha Add. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_scatterize' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_scatterize' --json
```

License MIT. Original NinoCut DSL v3 implementation based on the public CycoreFX HD 1.8.9 manual and Adobe After Effects documentation; no third-party source code or assets.
