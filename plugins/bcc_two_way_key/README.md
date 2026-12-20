# BCC+ Two Way Key

NinoCut MainFX effect `com.themikudev.mainfx.bcc_two_way_key` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Two Way Key** (BCC Key and Blend), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the layer to key. No extra inputs are required. Output is premultiplied RGBA8 at source dimensions (Matte views output opaque grayscale).

## Behavior

1. **Key matte (pass `tk_base`).** Source straight RGB is compared to `key_color` with a chroma-weighted YCbCr-like distance: `sqrt(dCb^2 + dCr^2 + 0.25*dY^2)` (Rec.709 luma, `Cb = B-Y`, `Cr = R-Y`). With `sim = similarity/100*0.9` and `soft = softness/100*0.6`, the key matte is `smoothstep(sim, sim+soft+1e-4, distance)`: 0 inside Similarity (removed), 1 beyond it.
2. **Keep restore.** The same distance to `keep_color` with radius `rK = keep_similarity/100*0.9` gives `keep = 1 - smoothstep(rK, rK+0.15, distanceKeep)`. Combined matte `m = clamp(max(keyMatte, keep), 0, 1) * sourceAlpha`.
3. **Post Blur (pass `tk_blur`).** At 0% the matte passes through untouched (early-out, single pass read). Above 0%, a 3x3 Gaussian-weighted average with `sigma = 0.15 + 1.6 * post_blur/100` pixels is computed (9 nearest taps).
4. **Gamma and Alpha Offset (final shader).** `m = clamp(m^(1/gamma) + alpha_offset, 0, 1)`.
5. **Choke.** Positive: `m = mix(m, min(m, 4-neighbour min), choke/100)` (erode/shrink). Negative: `m = mix(m, max(m, 4-neighbour max), -choke/100)` (dilate/expand). Neighbours use the same gamma/offset transform.
6. **Region of Interest.** `top_left` / `bot_right` (normalized frame fractions, corners reordered) define a rectangle; the oval is inscribed in it. `region_of_interest` = All, Inside/Outside Rectangle, Inside/Oval decides which pixels are processed. Outside the ROI: `outside_region` = Crop forces the generated matte to 0 (existing alpha cropped to the ROI); *Use Existing Alpha* returns the original source pixel including its existing alpha untouched.
7. **Render View / Output.**
   - View `Matte` / `Matte Invert`: opaque grayscale matte / inverse.
   - View `Mask Transparent Pixels`: opaque preview `mix(gel_color, sourceStraight, matte)`, so transparent (matte 0) pixels are covered with the gel color.
   - View `Output` → `output` = **Key** (source straight RGB × matte, alpha = matte), **Key Invert** (same with 1-matte), **Matte**, **Matte Invert**, **Gel** (gel_color × matte, alpha = matte), **Gel Invert** (gel_color × (1-matte), alpha = 1-matte).

### Clean-room approximations and limits

- The public research notes list View (Output / Matte / Matte Invert / Mask Transparent Pixels), Output (Key / Key Invert / Matte / Matte Invert / Gel / Gel Invert), Gel Color, Key Color, Similarity, Keep Color, Keep Similarity, Softness, Post Blur, Gamma, Alpha Offset, Choke, Region of Interest (All / Inside/Outside Rectangle / Inside/Outside Oval, Top-Left, Bot-Right, Outside Region Crop / Use Existing Alpha) and GPU Rendering options, without formulas, option orders or defaults. All formulas, the chroma-weighted distance, constants (0.9 radii, 0.6 softness span, 0.15 keep fade, sigma 0.15..1.75 px) and numeric defaults/ranges are clean-room choices.
- **Post Blur** is a 3x3 Gaussian-weighted kernel (radius 1 pixel), not an arbitrary-radius blur; large blur amounts behave as a soft 1-pixel diffusion rather than a wide blur. **Choke** is a 4-neighbour min/max erosion/dilation, not a distance-transform choke.
- Matte math uses straight source RGB; output Key is re-premultiplied by the generated matte. The standalone "Gel" is the matte tinted by Gel Color; compositing the gel over another layer is left to the host.
- **Taps / fuel:** pass 1 reads 4 channels/pixel; pass 2 reads 9 matte taps only when `post_blur > 0` (1 otherwise); the final shader reads 4 source channels + 1 matte tap, plus 4 neighbour matte taps only when `choke != 0`. Worst case ~22 taps/pixel, no unbounded loops, well inside the 1024 fuel/pixel host allowance.

## Parameters

| Name | Type | Default | Range / Options | Group | Animatable |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Matte Invert, Mask Transparent Pixels | Effect controls | no |
| output | enum | Key | Key, Key Invert, Matte, Matte Invert, Gel, Gel Invert | Effect controls | no |
| gel_color | color | #ff0000 | - | Effect controls | yes |
| key_color | color | #00ff00 | - | Effect controls | yes |
| similarity | float | 25 | 0..100 | Effect controls | yes |
| keep_color | color | #ffcc99 | - | Effect controls | yes |
| keep_similarity | float | 25 | 0..100 | Effect controls | yes |
| softness | float | 10 | 0..100 | Effect controls | yes |
| post_blur | float | 0 | 0..100 | Effect controls | yes |
| gamma | float | 1 | 0.1..4 | Effect controls | yes |
| alpha_offset | float | 0 | -1..1 | Effect controls | yes |
| choke | float | 0 | -100..100 | Effect controls | yes |
| region_of_interest | enum | All | All, Inside Rectangle, Outside Rectangle, Inside Oval, Outside Oval | Region Group | no |
| top_left | vec2 | [0, 0] | [0, 0] | Region Group | yes |
| bot_right | vec2 | [1, 1] | [1, 1] | Region Group | yes |
| outside_region | enum | Crop | Crop, Use Existing Alpha | Region Group | no |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | no |

## Inputs

None. Uses the implicit `source` layer only.

## Presets

`green_screen_key`, `blue_screen_key`, `red_screen_key`, `skin_tone_restore`, `soft_key`, `clean_core`, `matte_check`, `gel_preview`, `roi_rect_key`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_two_way_key --check --json
Build.exe --dir plugins/bcc_two_way_key --out dist/bcc_two_way_key.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_two_way_key --effect-preset green_screen_key`. MIT license.
