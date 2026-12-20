# ShrinkRay

NinoCut MainFX clean-room remake of **Universe - ShrinkRay** (Maxon / Red Giant Universe, category Stylize, catalog fx-rg-universe-shrinkray, plugin id com.themikudev.mainfx.universe_shrinkray). Output: source-sized premultiplied rgba8.

Written only from public research notes (research/parts/redgiant_u05.md, research/docs/maxon/Stylize_shrinkray.md); no Red Giant code, binaries or presets were used. The notes document the controls, suggested ranges for Focus Rotation (0-180), Blur Gain (0-4 max), Saturation (-1.0 fully desaturates), Saturate default on, Mask View and the six tilt-shift presets; no blur formula, numeric defaults or preset names are published, so all defaults, ranges, formulas and preset looks below are clean-room choices.

## Behavior

1. **Blur (sr_h, sr_v, rgba32f).** Two separable 5-tap Gaussians (normalized weights 0.054488685, 0.244201342, 0.402619947 at offsets -2s, -s, 0, +s, +2s) on premultiplied RGBA with sigma s = Blur Amount/100 * 48 px (0..48 px), nearest sampling and clamp addressing. If sigma < 0.125 px the passes copy the source through. Blurred straight RGB = pass RGB / alpha * (1 + Blur Gain) (clamped 0..4); the gain therefore brightens only pixels mixed with the blurred image.
2. **Focus band (shader).** Rotate the pixel offset from Focus Position * (width, height) by Focus Rotation; half extents hw = Focus Width/200 * width, hh = Focus Height/200 * height. Signed inside distance d = min(hw - |lx|, hh - |ly|). Falloff width f = Blur Falloff/100 * min(hw, hh) * 0.5; focus = smoothstep(0, f, d) (1 inside, 0 outside, hard cut when Blur Falloff = 0). Blur mask b = 1 - focus.
3. **Patches.** Two optional rotated rectangles (Show Patch, Patch Type, Patch Position, Patch Width/Height percent of frame, Patch Rotation 0..180, Patch Blur Falloff) use the same signed-distance smoothstep mask m. A Blur patch sets b = max(b, m); a Focus patch sets b = b * (1 - m). Patch 1 defaults to Blur, Patch 2 to Focus.
4. **Mix and tone.** Image = mix(sharp, blurred, b), straight RGB. If Saturate is on: luma = Rec.709 luma, rgb = mix(luma, rgb, 1 + Saturation) (Saturation -1..1, neutral 0). If Contrast is on: rgb = (rgb - 0.5) * (1 + Contrast Strength) + 0.5 (strength -1..1, neutral 0).
5. **Mask View.** When on, the in-focus amount 1 - b keeps the tone-adjusted colour while blurred pixels are shown in grayscale (mix(gray, color, 1 - b)).
6. **Output.** Clamp straight RGB 0..1, premultiply by the unchanged source alpha, output rgba8.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mask_view | bool | false | bool | View | Previews where the tilt-shift applies: the in-focus mask area stays coloured while blurred areas are shown in grayscale (documented Mask View). |
| focus_position | vec2 | [0.5, 0.5] | normalized vec2 | Modify the Effect | Centre of the focus band in normalized layer coordinates (Focus Position cross-hair). |
| focus_height | float | 24 | 0..200 (%) | Modify the Effect | Height of the in-focus band as a percentage of frame height (24 = 24% of the frame). |
| focus_width | float | 100 | 0..200 (%) | Modify the Effect | Width of the in-focus band as a percentage of frame width (100 = full width band). |
| focus_rotation | float | 0 | 0..180 (degrees) | Modify the Effect | Rotation of the focus band in degrees (documented 0..180). |
| blur_falloff | float | 25 | 0..100 (%) | Modify the Effect | Softens the boundary between focused and blurred areas; 0 gives a hard line, 100 feathers over half the smaller band half-size. |
| blur_amount | float | 50 | 0..100 | Blur & Tone | Softness of the area outside the focus mask; blur sigma = amount/100 * 48 px (0 = no blur, 100 = 48 px). |
| blur_gain | float | 0 | 0..4 (x) | Blur & Tone | Brightness gain applied to the blurred image areas (0 = none, 4 = documented maximum, multiplies blurred RGB by 1 + gain). |
| saturate | bool | true | bool | Blur & Tone | Enables the Saturation adjustment (documented on by default); off returns the original saturation. |
| saturation | float | 0 | -1..1 | Blur & Tone | Saturation adjustment: -1 fully desaturates, 0 neutral, +1 doubles saturation (factor 1 + saturation). |
| contrast_enable | bool | true | bool | Blur & Tone | Enables the Contrast adjustment; off returns the original contrast. |
| contrast_strength | float | 0 | -1..1 | Blur & Tone | Contrast strength: -1 flattens toward mid-gray, 0 neutral, +1 doubles contrast around 0.5 (factor 1 + strength). |
| patch1_show | bool | false | bool | Patch 1 | Activates patch 1 (documented Show Patch). |
| patch1_type | enum | Blur | Blur, Focus | Patch 1 | Patch 1 type: Blur forces blur inside the patch; Focus brings the patch area into sharp focus. |
| patch1_position | vec2 | [0.25, 0.25] | normalized vec2 | Patch 1 | Patch 1 centre in normalized layer coordinates. |
| patch1_width | float | 30 | 1..200 (%) | Patch 1 | Patch 1 width as a percentage of frame width. |
| patch1_height | float | 30 | 1..200 (%) | Patch 1 | Patch 1 height as a percentage of frame height. |
| patch1_rotation | float | 0 | 0..180 (degrees) | Patch 1 | Patch 1 rotation in degrees (documented 0..180). |
| patch1_falloff | float | 25 | 0..100 (%) | Patch 1 | Patch 1 edge falloff; 0 gives a hard patch edge. |
| patch2_show | bool | false | bool | Patch 2 | Activates patch 2 (documented Show Patch). |
| patch2_type | enum | Focus | Blur, Focus | Patch 2 | Patch 2 type: Blur forces blur inside the patch; Focus brings the patch area into sharp focus. |
| patch2_position | vec2 | [0.75, 0.75] | normalized vec2 | Patch 2 | Patch 2 centre in normalized layer coordinates. |
| patch2_width | float | 30 | 1..200 (%) | Patch 2 | Patch 2 width as a percentage of frame width. |
| patch2_height | float | 30 | 1..200 (%) | Patch 2 | Patch 2 height as a percentage of frame height. |
| patch2_rotation | float | 0 | 0..180 (degrees) | Patch 2 | Patch 2 rotation in degrees (documented 0..180). |
| patch2_falloff | float | 25 | 0..100 (%) | Patch 2 | Patch 2 edge falloff; 0 gives a hard patch edge. |

## Presets
| Preset | Description |
| --- | --- |
| classic_tilt | Balanced horizontal tilt-shift band in the middle of the frame. |
| strong_miniature | Narrow focus band with heavy blur and strong colour/contrast boost. |
| top_band | Sharp horizon band near the top, lower two-thirds blurred. |
| bottom_band | Sharp foreground band near the bottom, upper frame blurred. |
| diagonal_tilt | Wide rotated focus band at 35 degrees. |
| twin_patch_focus | Narrow focus band with a Focus patch and a Blur patch. |

## Clean-room approximations

- **Documented**: Mask View, Focus Position, Focus Height, Focus Width, Focus Rotation (0-180), Blur Falloff (0 = hard line), Blur Amount (toward 0 sharper / 100 softest), Blur Gain (0-4 max), Saturate (on by default), Saturation (-1.0 fully desaturated), Contrast checkbox, Contrast Strength, two Patch Controls (Show Patch, Patch Type Blur/Focus, Patch Position, Patch Width/Height, Patch Rotation 0-180, Patch Blur Falloff, 0 = hard line) and 6 bundled tilt-shift presets (names unpublished).
- **Clean-room choices**: all numeric defaults and ranges (Focus Position [0.5, 0.5], Focus Height 24%, Focus Width 100%, Focus Rotation 0, Blur Falloff 25%, Blur Amount 50, Blur Gain 0, Saturation 0, Contrast Strength 0, patch positions [0.25, 0.25] / [0.75, 0.75], patch size 30%, patch falloff 25%); interpreting the focus band as a rotated rectangle with percentage extents; the 5-tap Gaussian with maximum sigma 48 px; the falloff width formula; Blur Gain multiplying only the blurred layer; saturation/contrast formulas; and all six preset names/looks.
- Blurring uses nearest pass sampling and alpha-normalized straight colour, so semi-transparent edges can show slight halos around blurred areas (opaque footage is unaffected). Blur sigma is fixed at 48 px maximum, so very large frames give a comparatively tighter miniature band than an unbounded rack-focus blur would.

## Fuel and limits

- Passes: 2 rgba32f passes + final shader (limit 8).
- Per pixel: sr_h uses 5 nearest taps x 4 channels from source (20 reads, or 4 when sigma < 0.125); sr_v uses 5 nearest pass taps x 4 channels (20 reads); the shader reads 3 pass channels + 4 source channels and evaluates both patches with a few trig/arithmetic ops. No loops, buffers, state or extra inputs; nearest sampling only.
- Cost is constant per pixel independent of Blur Amount, Rotation and active patches; designed for the SDK 1.8.0 fuel budget min(2B, 200M + px*1024). Build-only validation (no CLI renders were run).

## Build

    Build.exe --dir plugins\universe_shrinkray --check --json
    Build.exe --dir plugins\universe_shrinkray --out D:\fx\ninocut-fx-test\wave7\universe_shrinkray\plugin.wasm --no-package --json

License MIT. Original NinoCut DSL v3 clean-room implementation from public research notes.
