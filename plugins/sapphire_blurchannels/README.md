# BlurChannels

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_blurchannels` - clean-room 1:1 remake of Boris FX Sapphire 2027 -> Blur+Sharpen -> BlurChannels (`S_BlurChannels`, catalog `fx-sapphire-blurchannels`). Built only from the public Boris FX documentation (effect page, summary index, general info); no Sapphire code or binaries were used.

## Behavior
BlurChannels blurs each RGBA channel independently by an arbitrary width using a Gaussian, triangle or box filter. Blur Amount scales all channels; Blur Red/Green/Blue/Alpha set each channel width relative to Blur Amount; Blur Rel X/Y makes the blur more horizontal or vertical. Post-blur controls scale brightness and channels, add gray/channel offsets, and mix the original source back in. An optional matte restricts the blur to bright matte regions, Soft Borders softens frame edges, and Opacity selects the alpha processing model. Cost per pixel is fixed (5-tap 1D kernels per active channel), so even very large widths render fast.

## Formula (explicit NinoCut clean-room definition)
The Sapphire documentation describes the controls but not the internal formulas, so NinoCut uses this explicit model (pixel centers at integer coordinates, y down, premultiplied RGBA8 source):

- **Channel widths:** `w_c = Blur Amount * factor_c` (`factor_c` = Blur Red/Green/Blue/Alpha). Horizontal width `hx_c = w_c * clamp(Blur Rel.x, 0, 4)`; vertical width `hy_c = w_c * clamp(Blur Rel.y, 0, 4)`. Set Blur Rel.x = 0 for vertical-only blur, Blur Rel.y = 0 for horizontal-only blur. A channel axis with width `< 0.01` px is inactive and passes through unchanged.
- **Subpixel:** On (default) fractional widths are sampled with bilinear taps. Off: each axis width is rounded to the nearest integer pixel (`floor(w + 0.5)`), giving integer tap offsets and stepped animation.
- **Kernels:** with `h` = axis width, the kernel spans `-h..+h`; taps `k = -2,-1,0,1,2` sit at offset `k * h / 2`:
  - `Gauss` (default): sigma = `h / 2`, weights `exp(-0.5 k^2) / 2.4837018` = `{0.0544887, 0.2442013, 0.4026200, 0.2442013, 0.0544887}`.
  - `Triangle`: pyramid weights `{0, 0.25, 0.5, 0.25, 0}` (the `|k| = 2` taps have zero weight and are skipped).
  - `Box`: uniform weights `{0.2, 0.2, 0.2, 0.2, 0.2}` over `[-h, h]` (5-point quadrature of the rectangular kernel).
- **Passes:** `mprep` (monochrome matte, computed only when use_matte is on) -> `prep` (working domain, matte-weighted numerators) -> `bh` horizontal blur -> `bv` vertical blur -> `dh`/`dv` per-channel matte weights -> final `shader`. The 2D blur is the separable product of the horizontal and vertical 1D kernels.
- **Opacity / working domain:**
  - `Normal` (default): source RGB is un-premultiplied (`rgb / a`, zero when `a = 0`), straight RGB and alpha are blurred, and the output is re-premultiplied by the resulting alpha (`clamp(straight, 0, 1) * out_alpha`).
  - `As Premult`: stored premultiplied RGBA is blurred directly and output premultiplied (no re-multiplication).
  - `All Opaque`: input alpha is ignored (treated as 1), stored RGB is blurred, output alpha = 1.
- **Soft Borders:** Off (default): out-of-frame taps clamp to the nearest edge pixel, so the frame keeps a sharp edge. On: out-of-frame taps contribute zero (transparent outside) while their kernel weights remain in the normalizer, so borders fade toward transparent/dark. In Normal mode straight RGB also fades toward zero, so borders darken slightly more than a pure alpha fade.
- **Matte (optional input, `use_matte`):** pass `mprep` computes once per pixel `m = clamp(Rec.709 luma of stored matte RGB (0.2126 R + 0.7152 G + 0.0722 B), 0, 1)` for Matte Use = Luma, or `clamp(matte alpha, 0, 1)` for Alpha; `invert_matte` replaces `m` by `1 - m`. In `prep`, channels active on at least one axis are multiplied by `m(x,y)`. The blur is a normalized masked convolution with each channel's own kernel: numerator `N_c = blur_c(m * src_work_c)` (passes `bh`, `bv`) and denominator `D_c = blur_c(m)` (passes `dh`, `dv`); `masked_c = N_c / D_c` (fallback `src_work_c` when `D_c < 1e-5`). The result is gated by the pixel's own matte: `b_c = mix(src_work_c, masked_c, m(x,y))`. Matte-black pixels stay untouched and contribute nothing; soft matte values scale weights smoothly. Matte restricts only the blur; color controls below still apply. With Soft Borders on, out-of-frame tap weights are counted at full weight in `D_c` (transparent zero contribution), so an all-white matte matches the unmasked soft-border fade.
- **Post-blur controls (in working domain):** `R' = b_R * Scale Red * Brightness`, `G' = b_G * Scale Green * Brightness`, `B' = b_B * Scale Blue * Brightness`, `A' = b_A * Scale Alpha` (Brightness does not scale alpha). Offset Darks adds `clamp(Offset Darks, -8, 2) * clamp(1 - luma(R',G',B'), 0, 1)` to R', G' and B' (luma computed on the clamped RGB values), so darker regions receive more of the offset. Then per-channel `Offset Red/Green/Blue/Alpha` are added. Mix With Source interpolates `out = mix(result, source_work, mix_with_source)` (0 = blurred result, 1 = original).
- **Output:** clamped to `[0, 1]` and written premultiplied per the Opacity mode above.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_amount | float | 0.4 | 0..100 (px) | Scales the blur width of all channels (the axis half-width h; 0 disables blur). Constant cost per pixel regardless of value. |
| blur_red | float | 0 | 0..10 (x amount) | Red channel blur width relative to Blur Amount (red width = blur_amount * blur_red). 0 keeps red unblurred. |
| blur_green | float | 0.5 | 0..10 (x amount) | Green channel blur width relative to Blur Amount. |
| blur_blue | float | 1 | 0..10 (x amount) | Blue channel blur width relative to Blur Amount. |
| blur_alpha | float | 0 | 0..10 (x amount) | Alpha channel blur width relative to Blur Amount. 0 keeps alpha unblurred. |
| blur_rel | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Relative horizontal (x) and vertical (y) blur widths. x = 0 gives vertical-only blur; y = 0 gives horizontal-only blur. Clamped to 0..4 in the shader. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the RGB result (not alpha). |
| scale_red | float | 1 | 0..10 (x) | Scales the blurred red channel. |
| scale_green | float | 1 | 0..10 (x) | Scales the blurred green channel. |
| scale_blue | float | 1 | 0..10 (x) | Scales the blurred blue channel. |
| scale_alpha | float | 1 | 0..10 (x) | Scales the blurred alpha channel. |
| offset_darks | float | 0 | -8..2 (gray) | Adds this gray value to darker regions of the RGB result: added value = offset_darks * (1 - luma) where darker pixels receive more of the offset. Negative values increase contrast. |
| offset_red | float | 0 | -8..2 (gray) | Adds this value to the red channel of the result. |
| offset_green | float | 0 | -8..2 (gray) | Adds this value to the green channel of the result. |
| offset_blue | float | 0 | -8..2 (gray) | Adds this value to the blue channel of the result. |
| offset_alpha | float | 0 | -8..2 (gray) | Adds this value to the alpha channel of the result. |
| mix_with_source | float | 0 | 0..1 (0..1) | Interpolates between the blurred result (0) and the original source (1). 0.1 mixes only a little source in for a misty look. |
| filter | enum | "Gauss" | Box, Triangle, Gauss | Convolution filter shape: Box (rectangular, 5 equal taps), Triangle (pyramid, 3 non-zero taps), Gauss (smoothest, 5 Gaussian taps). |
| subpixel | bool | true | bool | On: fractional blur widths use bilinear taps for smooth animation. Off: each axis width is rounded to the nearest integer pixel, giving stepped animation and integer tap offsets. |
| use_matte | bool | false | bool | NinoCut adapter: when enabled, the optional matte input restricts the blur (white = blurred and contributing, black = untouched and excluded). Enable together with --effect-input matte=<image>; when off, the matte input is ignored. |
| invert_matte | bool | false | bool | Inverts the matte so the blur applies to matte-black areas instead of matte-white areas. No effect unless use_matte is on and a matte is supplied. |
| matte_use | enum | "Luma" | Luma, Alpha | How the matte input is reduced to a monochrome matte: Luma = 0.2126 R + 0.7152 G + 0.0722 B of the stored matte RGB; Alpha = the matte alpha channel only. |
| soft_borders | bool | false | bool | On: out-of-frame blur taps contribute transparent zero so borders fade softly. Off: out-of-frame taps clamp to the edge pixel and the frame keeps a sharp edge. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling: Normal un-premultiplies RGB, blurs straight RGB and alpha, then re-premultiplies by the resulting alpha; As Premult blurs the stored premultiplied values directly; All Opaque ignores input alpha (treated as 1) and outputs alpha 1. |
| show_blur_amount | bool | true | bool | On-screen Blur Amount widget toggle in After Effects/Premiere. Stored for parity; it has no pixel effect in NinoCut. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| matte | matte | no | Optional restriction matte used only when `use_matte` is true; pass with `--effect-input matte=<image>`. White/bright = blurred and contributing, black = untouched and excluded. |

`use_matte` is a NinoCut adapter parameter: NinoCut has no implicit "input present" flag, so the declared optional matte cannot be auto-detected. Enable `use_matte` (or use preset `matte_gated`) together with `--effect-input matte=<image>`.

## Alpha, color and defaults
- Output is `rgba8`, same dimensions, premultiplied RGBA.
- Defaults are the documented Sapphire defaults: Blur Amount 0.4, Blur Red 0, Blur Green 0.5, Blur Blue 1, Blur Alpha 0, Blur Rel [1, 1], Brightness 1, Scales 1, Offsets 0, Mix With Source 0, Filter Gauss, Subpixel on, Invert Matte off, Matte Use Luma, Soft Borders off, Opacity Normal, Show Blur Amount on. With defaults only green (0.2 px width) and blue (0.4 px width) are blurred.
- `Show Blur Amount` is an After Effects/Premiere on-screen widget toggle; it is stored for manifest parity and has no pixel effect.
- Equal channel factors with the same filter reproduce an ordinary separable Gaussian/triangle/box blur; unequal factors give chromatic channel-dependent blur.

## Caps and approximations
- Documented ranges "0 or greater" are capped to finite manifest bounds: Blur Amount 0..100, Blur channel factors 0..10, Blur Rel 0..4 (shader clamp), Brightness/Scales 0..10, Offsets -8..2, Mix With Source 0..1. Out-of-manifest values are clamped in the shader.
- All three filters are 5-tap (or 3 non-zero tap) 1D fixed kernels; Triangle and Box weights are discrete quadratures of the documented pyramid/rectangular shapes, and Gauss uses sigma = width / 2. Very large widths stay constant cost but become sparsely sampled bilinear taps (possible banding/ghosting beyond the frame resolution; not a multi-scale pyramid blur).
- Soft Borders adds no canvas pixels (NinoCut output dimensions are fixed at "same"); transparent borders are modeled as zero contribution from out-of-frame taps, fading edges inward.
- Offset Darks, matte normalization, per-channel kernel denominators, and alpha handling for asymmetric channel widths are clean-room choices documented above because the public docs describe the controls only qualitatively.
- **Fuel / passes:** 7 passes including the shader (limit 8). `mprep` samples the matte once per pixel (1 nearest Alpha read or 3 nearest RGB reads, only when use_matte is on); `prep` uses 0 or 1 pass tap; `bh` and `bv` use at most 5 bilinear pass taps per active channel per axis: 20 taps/pixel with default active channels (green + blue), 40 when all four channels blur. With `use_matte` on, `dh`/`dv` add up to 40 pass taps (all four channels active), about 90 pass taps/pixel total; with it off those loops are skipped and no matte input is read. Per-pixel cost is independent of blur width and tuned to stay within the 200M fuel/frame budget at 64x64.

## Presets
| Preset | Description |
| --- | --- |
| blue_soften | Default-like chroma split at a visible width: blue 4 px, green 2 px, red/alpha untouched. |
| chroma_spread | Different Gaussian widths per channel (red 1.5 px, green 4.5 px, blue 9 px, alpha untouched). |
| box_horizontal | Horizontal-only box blur of RGB at 8 px with sharp clamped edges. |
| triangle_vertical | Vertical-only triangle blur of RGB at 6 px. |
| misty_mix | Soft Gaussian blur of all four channels at 3 px with 25% of the original source mixed in. |
| soft_borders_fade | Gaussian blur of all channels at 3 px fading toward transparent borders (Soft Borders on) with 10% source mixed in. |
| matte_gated | Gaussian blur of all channels at 5 px restricted to bright matte regions (pass --effect-input matte=<image>). |
| dark_offset_contrast | Subtle triangle channel blur with negative Offset Darks (-0.35) to deepen darker regions. |

## Build and test
- `Build.exe --dir plugins\sapphire_blurchannels --check --json`
- `Build.exe --dir plugins\sapphire_blurchannels --json`

License: MIT. Original NinoCut DSL v3 clean-room implementation.