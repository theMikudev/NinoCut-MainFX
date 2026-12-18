# ScanLines

Clean-room NinoCut MainFX v3 remake of the **Boris FX Sapphire 2027 – ScanLines** effect (Other Stylize), rebuilt from public research notes (documented controls, defaults and input descriptions) without copying any vendor code. The effect turns the source into a color-TV-monitor style scan-line image, optionally adding grain, per-channel line offsets, source pre-smoothing and a matte.

- Plugin id: `com.themikudev.mainfx.sapphire_scanlines`
- Effect name: `ScanLines`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` (premultiplied RGBA) and optional matte input **`mask`** (`role: matte`, `--effect-input mask=<png>`).

## Behavior

1. **Source smoothing (Smooth Source).** When Smooth Source > 0, the source is blurred by a capped separable Gaussian: a horizontal 3-tap pass followed by a vertical 3-tap pass (passes `sl_src_h`, `sl_src_v`), with taps at offsets \(-\sigma, 0, +\sigma\) and weights \(e^{-0.5}, 1, e^{-0.5}\) divided by 2.2130613, where \(\sigma = \text{Smooth Source}\) pixels. At 0 the passes reduce to a single nearest copy of the source.
2. **Opacity mode (Opacity).** `Normal` unpremultiplies the (smoothed) source by its smoothed alpha, processes straight RGB and re-premultiplies by the source alpha; the alpha channel is passed through unchanged. `As Premult` processes the premultiplied RGB directly (results stay premultiplied, alpha unchanged; less correct on partially transparent pixels by design). `All Opaque` treats RGB as straight opaque color, ignores source alpha and outputs alpha 1.
3. **Scan-line pattern.** Let \(c_x=(W-1)/2\), \(c_y=(H-1)/2\), \(\theta=\text{Lines Angle}\cdot\pi/180\). Coordinates along/across the lines are \(u=(x-c_x)\cos\theta+(y-c_y)\sin\theta\) and \(q=-(x-c_x)\sin\theta+(y-c_y)\cos\theta\). At angle 0 the pattern varies with \(y\) (horizontal lines); at 90 with \(-x\) (vertical lines). One line period is \(H / \text{Lines Frequency}\) pixels, using the frame height as the fixed reference at every angle (non-square frames are not stretched). With \(f=\max(\text{Lines Frequency},1)\) and reference height \(H\), the base phase in line periods is
   \(\phi_0 = \text{Lines Shift} + q \cdot f / H\).
   Each channel \(c\in\{R,G,B\}\) uses \(\phi_c=\phi_0 + \text{Shift}_c\) (Shift Red / Shift Green / Shift Blue in line periods; period 1 equals 0).
4. **Line profile and sharpness.** With \(t=\operatorname{fract}(\phi_c)\), the periodic wave is \(w(t)=0.5+0.5\cos(2\pi t)\) (1 on a line center, 0 at the gap center). Edge softness is \(k=0.5/(1+7\cdot\max(S,0))\) and modulation depth is \(d=\min(\max(S,0),1)\), where \(S=\text{Lines Sharpness}\). The line multiplier is
   \(m_c(t)=1-d\cdot\bigl(1-\operatorname{smoothstep}(0.5-k,\,0.5+k,\,w(t))\bigr)\in[0,1]\), applied as \(C_c \leftarrow C_c\cdot m_c\). At Sharpness 0 the depth is 0 so \(m_c=1\) and the scan-line effect vanishes (as documented). Sharpness 1 gives full 0..1 modulation with smooth edges; values above 1 keep depth 1 and sharpen the transition further.
5. **Add Noise.** When Add Noise > 0, independent deterministic smooth value noise per RGB channel is added: \(n_c=(\text{noise2}(x',y',s_c)-0.5)\cdot 2\in[-1,1]\), with noise coordinates scaled by \(f\cdot\text{Noise Freq Rel}/H\) along the same rotated axes \(u,q\) plus fixed offsets, seeds offset by \(\text{frame}\cdot 0.618\bmod 4096\), and amplitude \(\text{Add Noise}\) (added to each channel after the line multiplier).
6. **Grade.** In the documented order: \(C\leftarrow C\cdot\text{Brightness}\); \(C\leftarrow C\cdot\text{Scale Color}\) per channel; \(C\leftarrow C+\text{Offset}\); gamma \(C\leftarrow\max(C,0)^{1/\text{Gamma}}\); saturation around Rec.709 luma \(Y=0.2126R+0.7152G+0.0722B\): \(C\leftarrow Y+(C-Y)\cdot\text{Saturation}\). The result is clamped to 0..1 and (in `Normal` mode) re-premultiplied by source alpha.
7. **Mask.** The optional `mask` input is sampled bilinearly, converted to a scalar using Mask Use (`Luma`: Rec.709 luminance of straight/unpremultiplied RGB; `Alpha`: alpha), and blurred with the same capped 3-tap separable Gaussian using \(\sigma=\text{Blur Mask}\) pixels (passes `sl_mask_h`, `sl_mask_v`). If Invert Mask is on the scalar becomes \(1-m\). The final RGB is \(\operatorname{mix}(\text{original source},\text{processed result},m)\): white mask areas show the effect result, black areas the source clip; alpha is unchanged. If no mask input is supplied, all mask samples are 0 and the effect is applied fully (mask treated as white), matching the documented "Mask defaults to None".

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| lines_frequency | float | 50 | 1..1000 (lines) | Number of scan lines across the frame height along the axis perpendicular to the lines (>= 1; values below 1 are clamped to 1 in the shader). |
| lines_sharpness | float | 1 | 0..10 | Scales the severity and edge steepness of the lines. 0 disables the scan-line pattern completely; values >= 1 reach full modulation depth (0..1 multiplier) and keep sharpening the transition edges. |
| lines_angle | float | 0 | -360..360 (degrees) | Rotation of the scan-line pattern in degrees. 0 gives horizontal lines; 90 gives vertical lines. The pattern rotates around the frame center. |
| lines_shift | float | 0 | -100..100 (lines) | Offsets the line pattern along its perpendicular axis in line periods. 1.0 equals 0.0 (one full period). |
| shift_red | float | 0 | -100..100 (lines) | Shifts the red scan-line pattern relative to the green/blue pattern, in line periods (e.g. -0.33 for an out-of-alignment TV look). |
| shift_green | float | 0 | -100..100 (lines) | Shifts the green scan-line pattern relative to the base pattern, in line periods. |
| shift_blue | float | 0 | -100..100 (lines) | Shifts the blue scan-line pattern relative to the base pattern, in line periods (e.g. 0.33). |
| add_noise | float | 0 | 0..10 | Amplitude of deterministic color noise added after the line pattern (each RGB channel gets independent smooth value noise in [-1, 1] scaled by this amount). 0 disables noise; noise animates per frame. |
| noise_freq_rel | float | 1 | 0.01..100 | Noise spatial frequency relative to Lines Frequency (both along and across the rotated line axes). Ignored when Add Noise is 0. |
| brightness | float | 1 | 0..10 | Multiplies the result brightness after the scan-line pattern and noise are applied. |
| scale_color | color | "#ffffff" | color | Per-channel RGB multiplier applied after Brightness (for example yellow [1, 1, 0] zeroes the blue channel). |
| offset | float | 0 | -10..10 | Gray value added to all channels after Scale Color (subtracted when negative). 0.5 is middle gray. |
| gamma | float | 1.5 | 0.1..10 | Gamma curve applied after Offset as pow(max(v, 0), 1 / Gamma). Values above 1 lift middle grays to compensate the darkening of the scan lines. |
| saturation | float | 1 | 0..10 | Scales color saturation around Rec.709 luma (0.2126 R + 0.7152 G + 0.0722 B). 0 yields monochrome, 1 is unchanged. |
| smooth_source | float | 0 | 0..200 (pixels) | Blurs the source with a capped separable 3-tap Gaussian (offsets -sigma, 0, +sigma along each axis) before scan lines are applied. 0 skips blurring. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha handling. Normal: unpremultiply, process straight color, re-premultiply and keep source alpha. As Premult: process the premultiplied RGB directly and keep source alpha. All Opaque: treat RGB as straight opaque color, ignore source alpha and output alpha 1. |
| mask_use | enum | "Luma" | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the sampled mask value with the same capped 3-tap separable Gaussian before use. Only affects renders that supply the mask input. |
| invert_mask | bool | false | bool | Inverts the mask so the effect is applied to black mask areas and the source is kept in white areas. Ignored when no mask input is supplied. |
| show_lines_angle | bool | false | bool | After Effects on-screen widget toggle (Show Lines Angle). Stored for manifest compatibility; it has no pixel effect in NinoCut. |

`show_lines_angle` is an After Effects/Premiere on-screen widget switch in the original plug-in; NinoCut has no on-screen widgets, so it is accepted and stored with no pixel effect.

## Presets

- **crt_classic**: Classic horizontal CRT monitor scanlines with light animated color grain.
- **rgb_misaligned**: Out-of-alignment television: red and blue scan lines shifted -0.33 and +0.33 periods.
- **vertical_blinds**: Vertical scan lines (Lines Angle 90) with mild desaturation and light grain.
- **soft_interlace**: Fine, subtle high-frequency interlace pattern.
- **green_phosphor**: Monochrome-green CRT terminal look with lifted noise floor.
- **bold_television**: Thick tilted lines with stronger grain, higher saturation and a pre-smoothed source.
- **monochrome_scanlines**: Saturated-free black and white monitor scan lines.

## Alpha and color notes

- Inputs and output are premultiplied RGBA8. `Normal` (default) keeps the source alpha channel and returns premultiplied output; fully transparent pixels remain 0. `As Premult` skips unpremultiply/re-premultiply; `All Opaque` outputs alpha 1 and ignores input alpha.
- Smooth Source blurs premultiplied RGBA (including alpha) before the opacity handling; the output alpha is always the original (unsmoothed) source alpha except in `All Opaque` mode.
- Scale Color is a plain RGB multiplier (default white [1,1,1]) following Brightness; Saturation follows Gamma as listed in the official controls table.

## Clean-room approximations and limits

- The official documentation lists controls, defaults and descriptions but not the internal formula. The exact periodic profile (cosine + smoothstep), sharpness-to-edge/depth mapping, noise generator, phase reference (frame height along the rotated axis), grade clamping (gamma on \max(C,0)), and the 3-tap Gaussian blurs are clean-room choices documented above.
- Blur radii are capped at 3 taps per axis (offsets \(\pm\sigma, 0\)); very large Smooth Source / Blur Mask values act as a coarse 3-tap blur rather than an exact wide Gaussian.
- Mask presence in NinoCut is detected per pixel from non-zero RGBA of the (blurred) mask input: an omitted mask or a fully zero/transparent region reads as absent and receives the full effect; opaque black mask pixels are detected through their alpha and keep the source.
- All sliders are bounded in the manifest (e.g. Lines Angle -360..360, Lines Sharpness 0..10, Add Noise 0..10, Smooth Source and Blur Mask 0..200, Freq/Rel min 1 / 0.01) even where the vendor lists an open "any" or "1 or greater" range.
- Noise is deterministic from pixel position and frame index (no ambient randomness); it changes every frame when Add Noise > 0.
- Fuel: at most 5 passes (4 capped 3-tap separable preparation passes + shader) with closed-form line math; no loops beyond the fixed 3-tap blur taps. Adaptive branches skip the blur taps when Smooth Source is 0 or Blur Mask is 0.
