# BCC+ Three Strip

NinoCut MainFX effect `com.themikudev.mainfx.bcc_three_strip` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Three Strip** (category BCC Film Style), implemented only from public documentation and repository research notes. No Boris FX code, binaries, LUTs or presets were used.

## Behavior

Three Strip recreates the highly saturated color of the Technicolor three-strip process, in which three black-and-white records are exposed through red, green and blue filters and recombined during printing. The WASM implementation uses **4 passes**:

1. **Isolation matte pass (`three_matte`)** — unpremultiplies the source to straight RGB, derives three strip records and multiplies them by per-channel exposure gains `gain = 2^((intensity - 50)/50 * 0.85)` (50 = 1.0, 100 = 1.80, 0 = 0.55):
   - `R_iso = clamp((R - 0.18 * max(G, B)) / 0.82, 0, 1)`
   - `G_iso = clamp((G - 0.18 * max(R, B)) / 0.82, 0, 1)`
   - `B_iso = clamp((B - 0.18 * max(R, G)) / 0.82, 0, 1)`
   - Subtracting 18% of the strongest other primary isolates each strip's primary, while division by 0.82 keeps white (1,1,1) at 1.0 and gray at the same gray. The pass stores `clamp(iso * gain, 0, 1)` in R/G/B.
2. **`three_blur_h` and `three_blur_v`** — per-channel 3-tap separable Gaussian (weights 0.25, 0.50, 0.25) of the strip mattes. Each channel uses its own offset `0.5 + smooth * 0.12` px from Red/Green/Blue Smooth (0.5..12.5 px reach), so smoothing can differ per strip. The horizontal pass samples the matte pass, the vertical pass samples the horizontal pass, both with bilinear filtering.
3. **Final shader** — for each channel, `matte = mix(raw_matte, blurred_matte, smooth/100)`, then dye-transfer tone shaping `strip = mix(matte, smoothstep(0, 1, matte), 0.45)` (increases separation and contrast). The strips are recombined directly as RGB and passed through the Color Correct chain:

Shared Color Correct chain used by both plugins:
- **Hue / Saturation**: RGB -> YIQ (Y = 0.299R + 0.587G + 0.114B, I = 0.596R - 0.274G - 0.322B, Q = 0.211R - 0.523G + 0.312B), rotate (I,Q) by the hue angle, scale by (1 + saturation/100), convert back with R = Y + 0.956I + 0.621Q, G = Y - 0.272I - 0.647Q, B = Y - 1.106I + 1.703Q.
- **Brightness** adds (brightness/100) * 0.35; **Contrast** multiplies around 0.5 by 1 + c (c >= 0) or 1 / (1 - 0.8c) (c < 0); **Gamma** raises RGB to 2^(-1.5 * gamma/100) so positive lightens midtones and negative darkens them.
- **Temperature**: positive cools (R *= 1 - 0.18t, G *= 1 - 0.04t, B *= 1 + 0.18t), negative warms.
- **Cyan/Magenta**: adds +0.12m to R and B and -0.12m to G (m = cyan_magenta/100). **Red / Green / Blue** add (value/100) * 0.25 to their channel.
- **Opacity / Mix with Original**: graded strips first blend with the straight source by Opacity/100, then with the source by Mix/100; Opacity 0 or Mix 100 is a neutral early-out in Output view (source returned unchanged). Diagnostic Red/Green/Blue Views bypass Opacity/Mix and display the post-Color-Correct strip channel as grayscale.

4. **Output** — clamp RGB, premultiply by the original source alpha and quantize to RGBA8. Alpha is preserved; dimensions are unchanged.

### Clean-room palette notes

- White and gray remain neutral (up to the S-curve brightening), while primaries and secondaries separate strongly: pure red/green/blue stay pure, cyan/yellow/magenta become brighter and more vivid. The 18% cross-subtraction and 0.45 S-curve blend are clean-room choices that approximate the documented "highly saturated, ultra-realistic color" of three-strip Technicolor.

## Parameters

| Name | Label | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- | --- |
| view | View | enum | Output | Output, Red, Green, Blue | Effect controls |
| opacity | Opacity | float | 100 | 0..100 | Effect controls |
| red_intensity | Red Intensity | float | 55 | 0..100 | Strips Group |
| red_smooth | Red Smooth | float | 10 | 0..100 | Strips Group |
| green_intensity | Green Intensity | float | 55 | 0..100 | Strips Group |
| green_smooth | Green Smooth | float | 10 | 0..100 | Strips Group |
| blue_intensity | Blue Intensity | float | 55 | 0..100 | Strips Group |
| blue_smooth | Blue Smooth | float | 10 | 0..100 | Strips Group |
| hue | Hue | float | 0 | -180..180 | Color Correct Group |
| saturation | Saturation | float | 0 | -100..100 | Color Correct Group |
| brightness | Brightness | float | 0 | -100..100 | Color Correct Group |
| contrast | Contrast | float | 0 | -100..100 | Color Correct Group |
| gamma | Gamma | float | 0 | -100..100 | Color Correct Group |
| temperature | Temperature | float | 0 | -100..100 | Color Correct Group |
| cyan_magenta | Cyan/Magenta | float | 0 | -100..100 | Color Correct Group |
| red | Red | float | 0 | -100..100 | Color Correct Group |
| green | Green | float | 0 | -100..100 | Color Correct Group |
| blue | Blue | float | 0 | -100..100 | Color Correct Group |
| mix_with_original | Mix with Original | float | 0 | 0..100 | Color Correct Group |
| gpu_rendering | GPU Rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Color Correct Group |

## Presets

| Preset | Description |
| --- | --- |
| technicolor_classic | Balanced three-strip Technicolor: punchy primaries, light matte smoothing and a touch of warmth. |
| vivid_musical | Bold musical/showcase look with boosted strips, higher saturation and contrast. |
| emerald_isle | Lush green-forward Technicolor with a cooler green cast. |
| warm_amber | Golden-age warmth with stronger reds, softer greens and amber temperature. |
| soft_pastel_strips | Soft-focus pastel musical: wide matte smoothing, lifted brightness and gentle contrast. |
| cool_sapphire | Jewel-toned cool look with a boosted blue strip and stronger blue presence. |

## Fidelity notes

- The official documentation lists **20 controls in 3 groups** (Effect controls: View, Opacity; Strips Group: Red/Green/Blue Intensity and Red/Green/Blue Smooth; Color Correct Group: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue, Mix with Original, GPU Rendering). All 20 are exposed with the documented labels and groups.
- The official docs do not publish numeric defaults, ranges or formulas; all defaults, ranges and math above are clean-room approximations.
- Red/Green/Blue Smooth is implemented as a true 3-tap separable spatial blur of each channel's isolation matte (not a full host-quality wide blur); max reach is 12.5 px.
- Red/Green/Blue Views return the post-Color-Correct graded strip channel as grayscale and bypass Opacity, Mix with Original and Mix blending.
- `gpu_rendering` is a parity-only no-op (Default, 16 Bit Float, 32 Bit Float and Disabled all use the same deterministic RGBA8 path). Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor and Continuum host controls are not implemented.

## Output and performance notes

- Output: `rgba8`, source dimensions (`same`), premultiplied RGBA with source alpha preserved; no extra inputs.
- Passes: 3 intermediate `rgba32f` passes (`matte`, `blur_h`, `blur_v`) + final shader = 4 of the maximum 8 passes. Each pass uses 3 bilinear taps per channel (9 taps per blur pass).
- Early-outs: Output view with Opacity 0 or Mix 100 returns the source directly in the final shader (the three matte/blur passes still run because passes execute for every frame).
- Deterministic per frame; no state, buffers, inputs, external textures or LUTs.
