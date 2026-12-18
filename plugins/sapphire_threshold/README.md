# Threshold (Sapphire 2027 clean-room remake)

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_threshold`, catalog id
`fx-sapphire-threshold`.

Clean-room 1:1 remake of **Boris FX Sapphire 2027 — Threshold (S_Threshold)**,
category **Adjust**, based only on public Boris FX documentation:
<https://borisfx.com/documentation/sapphire/ae/threshold/>. No Sapphire source
code or assets were used. The documentation defines the controls, defaults and
ranges but not the internal math, so the formulas below are honest clean-room
choices chosen to match the documented behavior.

## Function

Sets each color channel of the source clip fully on or fully off according to
a supplied threshold and softness, raising contrast independently per channel.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| threshold | float | 0.5 | 0..4 (level) | Source brightness midpoint of the thresholding. The per-channel threshold is Threshold plus the matching Threshold Add Color component. Documented Sapphire range is 0 or greater; NinoCut caps it at 4.0. |
| threshold_add_color | color | "#000000" | color | Color added to Threshold per R/G/B channel, raising that channel threshold independently. Black (0,0,0) has no effect. |
| softness | float | 0.2 | 0.001..1 (width) | Width of the smooth transition between off and on. Total channel ramp width is Softness * Soft Rel channel, centered on the channel threshold. |
| soft_rel_red | float | 1 | 0..4 (x) | Relative softness multiplier for the red channel (Red ramp width = Softness * Soft Rel Red). |
| soft_rel_green | float | 1 | 0..4 (x) | Relative softness multiplier for the green channel (Green ramp width = Softness * Soft Rel Green). |
| soft_rel_blue | float | 1 | 0..4 (x) | Relative softness multiplier for the blue channel (Blue ramp width = Softness * Soft Rel Blue). |
| saturation | float | 1 | -4..4 (x) | Scales RGB saturation around Rec.709 luminance before thresholding. 1 is unchanged, 0 gives monochrome, values above 1 push channels further apart. Documented range is any; NinoCut caps it at -4..4. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional Mask input is reduced to a monochrome mask: Luma uses Rec.709 luminance of the stored RGB channels; Alpha uses only the alpha channel. |
| blur_mask | float | 0.05 | 0..4 (sigma x8 px) | Gaussian blur applied to the Mask input before use. Clean-room mapping: sigma in pixels = Blur Mask * 8, evaluated as a 3x3 grid of bilinear taps. No effect unless use_mask is on. |
| invert_mask | bool | false | bool | Invert the blurred mask so the effect is applied where the mask is black and the source is kept where it is white. |
| use_mask | bool | false | bool | Enables the optional Mask input. NinoCut samples an unconnected optional image input as zero, so this switch stands in for Sapphire's Mask input being connected (None vs connected); off means full-frame effect. |

All float controls and the color control are animatable; enums and bools use
step semantics. `threshold`, `soft_rel_*` and `saturation` are clamped in
the shader to documented-safe bounds even though the manifest already bounds
them.

## Inputs

- `source` (implicit): RGBA8 premultiplied clip to process.
- `mask` (optional, role `matte`, `--effect-input mask=<image>`): white areas
  use the thresholded result, black areas keep the source, gray blends
  proportionally. In Sapphire the Mask input defaults to None; NinoCut samples
  an unconnected optional image input as zero, so the clean-room `use_mask`
  switch stands in for "Mask connected". With `use_mask` off the effect is
  full-frame and no mask taps are evaluated.
  - `mask_use`: `Luma` = Rec.709 luminance (0.2126 R + 0.7152 G + 0.0722 B)
    of the stored (premultiplied) mask RGB; `Alpha` = mask alpha channel only.
  - `blur_mask`: Gaussian blur before use. Clean-room mapping: sigma in
    pixels = `blur_mask * 8` (default 0.05 gives sigma 0.4 px), evaluated with
    a fixed 3x3 grid of bilinear taps spaced `clamp(0.7 * sigma, 1, 12)` px
    and normalized by the weight sum. This is an efficient Gaussian
    approximation, not an exact large-kernel Gaussian.
  - `invert_mask`: flips the blurred mask (effect applies to black areas).

## Formulas

Per pixel, with premultiplied RGBA input `(r,g,b,a)`:

1. **Unpremultiply:** `A = clamp(a,0,1)`; straight RGB `s = clamp(rgb / A, 0, 1)`
   (0 when `A <= 0.00001`).
2. **Saturation (before thresholding):** `Y = 0.2126 sR + 0.7152 sG + 0.0722 sB`;
   `c' = Y + (s - Y) * saturation` per channel (not clamped, so overshoot from
   high saturation still compares against the thresholds).
3. **Per-channel threshold:** `T_c = threshold + addColor_c` (Threshold Add
   Color raises that channel's threshold; black = 0 has no effect).
4. **Per-channel softness:** ramp width `W_c = softness * softRel_c`,
   half-width `h_c = max(W_c / 2, 0.00001)`.
5. **Threshold response:** `out_c = smoothstep(T_c - h_c, T_c + h_c, c')` — 0
   below the ramp, 1 above it, smooth Hermite transition in between. A
   `soft_rel` of 0 collapses the ramp to a crisp step at 8-bit precision.
   Defaults (threshold 0.5, softness 0.2) ramp each channel over [0.4, 0.6].
6. **Mask weight:** `w = 1` when `use_mask` is off; otherwise the normalized
   blurred mask (Luma or Alpha), optionally inverted, clamped 0..1.
7. **Mask mix:** `rgb_out = mix(s, out, w)` per channel (black mask keeps the
   original straight source, white uses the thresholded result).
8. **Output:** `rgb = clamp(rgb_out * A, 0, 1)`, `alpha = A` (alpha copied
   unchanged, as documented for Sapphire Threshold; output is premultiplied
   RGBA8).

## Presets

| Preset | Summary |
| --- | --- |
| `crisp_bw` | Hard two-tone threshold at 0.2, saturation 0 (luminance). |
| `soft_mono` | Soft monochrome threshold at 0.45, softness 0.35. |
| `rgb_poster` | Independent RGB posterization at 0.5, softness 0.05, saturation 1.5. |
| `cool_highlights` | Threshold 0.5 + Add Color [0.12, 0.04, 0], softness 0.15, saturation 1.2. |
| `warm_shadows` | Threshold 0.45 + Add Color [0, 0.04, 0.10], softness 0.08, saturation 1.1. |
| `masked_pop` | Saturated RGB posterization through the Luma mask (`use_mask` on; pass `--effect-input mask=<image>`). |

## Defaults

`threshold=0.5`, `threshold_add_color=#000000`, `softness=0.2`,
`soft_rel_red/green/blue=1`, `saturation=1`, `mask_use=Luma`,
`blur_mask=0.05`, `invert_mask=false`, `use_mask=false`.

## Caps, approximations and notes

- Shared Sapphire Mocha/preset push-button controls are host UI and are not
  exposed; the optional Mask input covers the matte behavior.
- Documented ranges "0 or greater" / "any" are capped in NinoCut:
  `threshold` 0..4, `soft_rel_*` 0..4, `saturation` -4..4,
  `blur_mask` 0..4 (sigma up to 32 px mapped onto the 3x3 tap grid with tap
  spacing capped at 12 px), `softness` 0.001..1.
- Saturation is applied to the source before thresholding; the docs place it
  among the effect controls but do not state the order. This choice keeps
  channel outputs fully on/off as the documented function describes.
- `use_mask` is an extra NinoCut-only bool that makes the optional mask
  usable despite unconnected inputs sampling as zero.
- Mask Luma uses Rec.709 weights and the stored premultiplied RGB; Sapphire
  does not publish its luma weights or mask filter kernel.
- RGB processing is per-pixel, deterministic, with no randomness or clock use.
  With `use_mask` off the shader has no loops; with it on each pixel evaluates
  9 bilinear mask taps (10 taps including the source sample), well within the
  200M fuel/frame budget.
- Output format: `rgba8`, dimensions same as source.

## Build and test

```powershell
& 'D:x
inocut-sdk-v1.5.1plugin-sdkBuild.exe' --dir D:xNinoCut-MainFXpluginssapphire_threshold --check --json
& 'D:x
inocut-sdk-v1.5.1plugin-sdkBuild.exe' --dir D:xNinoCut-MainFXpluginssapphire_threshold --json
```

## License

MIT.
