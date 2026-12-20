# BCC Color Infrared

NinoCut MainFX effect `com.themikudev.mainfx.bcc_color_infrared` - a clean-room, single-pass-chain remake of the documented Boris FX Continuum 2027 effect **BCC+ Color Infrared** (BCC Art Looks; official docs page `bcc-infrared`), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Color Infrared is to mimic infrared filters used with infrared-sensitive film or sensors, yielding black-and-white images with glowing highlights.

### Clean-room model

1. **Prep pass `ci_prep`** (rgba32f): un-premultiplies source RGBA to straight RGB and converts it to monochrome with the **Black and White** filter weights:
   - Normal (0.2126, 0.7152, 0.0722), Red (0.60, 0.30, 0.10), Green (0.20, 0.65, 0.15), Blue (0.10, 0.25, 0.65), Yellow (0.45, 0.45, 0.10), Orange (0.55, 0.35, 0.10).
   - **Highlight** = `clamp((mono - 0.5) * 2, 0, 1)` (clean-room highlight threshold 0.5).
   - **Matte** = luma band `[position - range, position + range]`: `smoothstep(lo - 0.08, lo + 0.08, mono) * (1 - smoothstep(hi - 0.08, hi + 0.08, mono))`. Default position 0.5 / range 1 covers the full luma range (matte = 1). Lower Position selects darker values, higher Position selects whiter values; larger Range includes more whites.
   - Channels stored: R = mono, G = highlight, B = matte, A = source alpha.
2. **Blur passes `ci_blur_h` / `ci_blur_v`** (rgba32f): separable 5-tap binomial blur [1,4,6,4,1]/16 on all three channels with spacing `s = blur/2` pixels (bilinear sample, clamp wrap); `blur < 0.0001` early-outs to a center copy. The same passes blur both the highlight glow and the matte.
3. **Final shader**:
   - **Color Correct**: `v = pow(clamp((mono - 0.5) * (1 + contrast/100) + 0.5 + brightness/200, 0, 1), 2^(-gamma/100))`.
   - **Mist**: `mist = clamp(blurredHighlight, 0, 1) * mist_brightness/50` (default 50 = 1x, 100 = 2x). **Add**: `base + mist`; **Screen**: `1 - (1 - base) * (1 - clamp(mist, 0, 1))`.
   - **Matte gate**: `out = mix(source_mono, filtered, matte)`. **View = Matte** outputs the blurred matte alone.
   - Output is grayscale RGB (r = g = b), premultiplied by source alpha (preserved). **Mix with Original** `k`: premultiplied output = `mix(result * alpha, source_premul, k)`.

All numeric curves (B&W filter weights, highlight threshold 0.5, gamma/brightness scaling, matte band edges, 5-tap binomial blur, shared matte blur) are clean-room approximations. GPU Rendering, Mocha/PixelChooser and Compare Mode are shared Continuum controls and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Infrared look or matte preview. |
| black_and_white | enum | "Normal" | Normal, Red, Green, Blue, Yellow, Orange | Photographic B&W filter weights. |
| mist_blend | enum | "Screen" | Add, Screen | Highlight mist blend mode. |
| mist_brightness | float | 50 | 0..100 % | Mist gain = value / 50. |
| blur | float | 12 | 0..100 px | 5-tap separable blur spacing = blur/2 (also blurs the matte). |
| brightness | float | 0 | -100..100 | Adds brightness/200 to mono before gamma. |
| contrast | float | 0 | -100..100 | Gain 1 + contrast/100 around 0.5. |
| gamma | float | 0 | -100..100 | Exponent 2^(-gamma/100) (positive lightens). |
| position | float | 0.5 | 0..1 | Matte luma band centre. |
| range | float | 1 | 0..1 | Matte luma band half-width. |
| mix_with_original | float | 0 | 0..100 % | 0 = result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| infrared_classic | Default Normal B&W infrared. | Screen, mist 55, blur 14, contrast 15 |
| red_filter | Red-filter infrared with brighter, wider mist. | Red, Screen, mist 65, blur 18, contrast 20 |
| orange_add_glow | Orange-filter infrared with additive glow. | Orange, Add, mist 70, blur 24, gamma 15 |
| blue_filter_mist | Cool blue-filter infrared, subtle soft mist. | Blue, Screen, mist 40, blur 8, gamma 10 |
| matte_highlights | Matte band preview isolating highlights. | view Matte, position 0.65, range 0.25, blur 6 |
| crisp_green_infrared | Tight additive green-filter glow. | Green, Add, mist 45, blur 4, contrast 35, gamma -10 |
| banded_glow | Midtone matte band gates the infrared look. | position 0.5, range 0.35, blur 10, mist 60, contrast 18, gamma 8 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Four passes: `ci_prep` (0 taps), two separable 5-tap blur passes (15 pass fetches each when blur > 0; 3 center fetches when blur = 0), and a zero-tap final shader. No buffers, no loops, no extra inputs. Build validation with SDK 1.8.0 `Build.exe --check` and build pass; render validation is performed by the suite harness.
