# BCC Infrared

NinoCut MainFX effect `com.themikudev.mainfx.bcc_infrared` — a clean-room, four-stage remake of the documented Boris FX Continuum 2027 effect **BCC Infrared / BCC+ Infrared** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented effect mimics infrared-sensitive film or sensors: it yields black-and-white images with glowing highlights. It exposes 12 implemented controls (the 13th documented row, GPU Rendering, is a shared host control) in four groups: Effect controls, Mist Group, Color Correct Group and Matte Group.

### Clean-room model

1. **Pass `ir_prep`** (rgba32f): un-premultiplies source RGBA and applies the selected photographic B&W filter. Clean-room weights: Normal (0.2126, 0.7152, 0.0722), Red (0.60, 0.30, 0.10), Green (0.20, 0.65, 0.15), Blue (0.10, 0.25, 0.65), Yellow (0.45, 0.45, 0.10), Orange (0.55, 0.35, 0.10).
   - **Highlight** = `clamp((mono - 0.5) * 2, 0, 1)` (clean-room threshold 0.5).
   - **Matte** = luma band `[position - range, position + range]` with 0.08 soft edges: `smoothstep(lo-0.08, lo+0.08, mono) * (1 - smoothstep(hi-0.08, hi+0.08, mono))`. Position 0.5 / Range 1 gives matte 1 across the full luma range; higher Position selects whiter values, lower selects darker values; larger Range includes more values.
   - Channels stored: R = mono, G = highlight, B = matte, A = source alpha.
2. **Passes `ir_blur_h` / `ir_blur_v`** (rgba32f): separable 5-tap binomial blur `[1,4,6,4,1]/16` with tap spacing `blur/2` pixels, bilinear sample, clamped edges. Only G (highlight) and B (matte) are fetched and filtered, so the glow and matte share the same two passes. `blur < 0.0001` early-outs to center copies. The same blur applies to glow and matte as documented.
3. **Color Correct Group** (final shader): `v = pow(clamp((mono - 0.5) * (1 + contrast/100) + 0.5 + brightness/200, 0, 1), 2^(-gamma/100))`. Contrast pivots around 0.5; positive Gamma lightens midtones while 0 and 1 stay fixed.
4. **Mist Group**: `mist = clamp(blurredHighlight, 0, 1) * mist_brightness / 50` (50 = 1x, 100 = 2x). **Add**: `clamp(base + mist, 0, 1)`. **Screen**: `1 - (1 - base) * (1 - clamp(mist, 0, 1))`, retaining highlight detail.
5. **Matte gate and View**: `out = mix(original_mono, filtered_glow, blurredMatte)`; **View = Matte** outputs the blurred matte alone. The matte therefore selects where the color-corrected glow look applies while non-selected areas retain the original B&W-filtered monochrome (before color correction and glow).
6. **Output / Mix**: grayscale RGB premultiplied by preserved source alpha. **Mix with Original** `k`: premultiplied RGB = `mix(result * alpha, source_premul, k)`; 0 = result, 100 = original source.

All numeric constants (filter weights, highlight threshold 0.5, matte edge width 0.08, blur kernel, brightness/gamma scaling, matte gate source) are clean-room approximations because the public documentation does not specify internals. Shared Continuum controls (GPU Rendering, PixelChooser/Mocha, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Infrared look or blurred matte preview. |
| black_and_white | enum | "Normal" | Normal, Red, Green, Blue, Yellow, Orange | Photographic B&W filter weights. |
| mist_blend | enum | "Screen" | Add, Screen | How highlight mist combines with corrected mono. |
| mist_brightness | float | 55 | 0..100 % | Mist gain = value / 50. |
| blur | float | 10 | 0..100 px | 5-tap separable binomial blur spacing = blur/2; shared by glow and matte; 0 = copy early-out. |
| brightness | float | 0 | -100..100 | Adds brightness/200 before gamma. |
| contrast | float | 12 | -100..100 | Gain 1 + contrast/100 around 0.5. |
| gamma | float | 0 | -100..100 | Exponent 2^(-gamma/100); positive lightens midtones. |
| position | float | 0.5 | 0..1 | Matte luma-band centre. |
| range | float | 1 | 0..1 | Matte luma-band half-width. |
| mix_with_original | float | 0 | 0..100 % | 0 = result, 100 = source. |

### Inputs

None. The effect uses only the implicit `source` input.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| ir_classic | Default Normal-filter infrared. | Screen, mist 55, blur 10, contrast 12 |
| red_glow | Red-filter infrared, wider brighter mist. | Red, Screen, mist 65, blur 18, contrast 20 |
| orange_add | Orange-filter additive glow, lifted midtones. | Orange, Add, mist 68, blur 22, gamma 15 |
| blue_soft | Cool blue filter, subtle tight mist. | Blue, Screen, mist 40, blur 7, gamma 8 |
| matte_band | Upper-highlight matte preview. | view Matte, position 0.65, range 0.25, blur 6 |
| green_crisp | Green filter, tight additive glow, strong contrast. | Green, Add, mist 45, blur 4, contrast 35, gamma -10 |
| bright_airy | Yellow-filter high-key look with large soft glow. | Yellow, Screen, mist 80, blur 34, brightness 8, gamma 18 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Four stages: `ir_prep` has zero texture taps; each blur pass performs 10 pass fetches when `blur > 0` (5 taps for G + 5 taps for B) or 2 center fetches when `blur = 0`; the final shader performs 3 pass fetches (mono, highlight, matte). No loops, no buffers, no state and no extra inputs. Build validation with SDK 1.8.0 `Build.exe --check` and build passes; rendering validation is performed by the suite harness.
