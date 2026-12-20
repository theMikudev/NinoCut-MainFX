# BCC Night Vision

NinoCut MainFX effect `com.themikudev.mainfx.bcc_night_vision` — a clean-room, six-stage remake of the documented Boris FX Continuum 2027 effect **BCC Night Vision / BCC+ Night Vision** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented effect reproduces the appearance of a night-vision lens: a green, glowing, grainy look. The 17 implemented controls cover all documented rows except the shared GPU Rendering control, in six groups: Effect Controls, Tint Group, Glow Group, Grain Group, Color Correct Group and Matte Group.

### Clean-room model

1. **`nv_prep`** (rgba32f): un-premultiplies source RGBA and applies the selected B&W filter. Clean-room weights: Normal (0.2126, 0.7152, 0.0722), Red (0.60, 0.30, 0.10), Green (0.20, 0.65, 0.15), Blue (0.10, 0.25, 0.65), Yellow (0.45, 0.45, 0.10), Orange (0.55, 0.35, 0.10).
   - **Highlight** = `clamp((mono - 0.5) * 2, 0, 1)` (glow source).
   - **Matte** = luma band `[position - range, position + range]` with 0.08 smoothstep edges. Position 0.5 / Range 1 produces matte 1 everywhere; higher Position selects whiter values, larger Range includes more values.
   - Channels: R = mono, G = highlight, B = matte, A = source alpha.
2. **Glow blur `nv_glow_h` / `nv_glow_v`** (rgba32f): separable 5-tap binomial blur `[1,4,6,4,1]/16` on the highlight channel G only, tap spacing `glow_blur/2` pixels, bilinear sampling with clamped edges. `glow_blur < 0.0001` early-outs to a center copy.
3. **Matte blur `nv_matte_h` / `nv_matte_v`** (rgba32f): separate separable 5-tap binomial blur on matte B only with spacing `matte_blur/2`; `matte_blur < 0.0001` early-outs to a center copy. This is the documented Matte Group blur, independent of the glow blur.
4. **Color Correct Group** (shader): `cc = pow(clamp((mono - 0.5) * (1 + contrast/100) + 0.5 + brightness/200, 0, 1), 2^(-gamma/100))`.
5. **Grain Group** (shader, early-out at Grain Amount 0):
   - Cell coordinates `u = x / grain_size`, `v = y / grain_size` (Grain Size 1..16 px; 1 = per-pixel grain, larger values = coarser cells).
   - **Sharp** grain = `hash3(floor(u)*0.731 + 1.3, floor(v)*0.917 + 5.7, frame*1.37 + 11.3) * 2 - 1`: one signed value per cell, re-seeded every frame.
   - **Smooth** grain = `noise2(u + 0.5, v + 0.5, frame*1.93 + 5.1) * 2 - 1`: smooth deterministic value noise, re-seeded every frame.
   - **Softness** `s = grain_softness/100` blends `grain = mix(sharp, smooth, s)`. Grain Softness therefore trades hard-edged noise cells (low) for soft blurry noise (high), a procedural approximation of the documented grain blur.
   - `grainy = clamp(cc + grain * grain_amount/100 * 0.5, 0, 1)`.
6. **Tint Group**: `tint_rgb = clamp(rgb(tint_color)) * grain`, then `tinted = mix(grayscale(grainy), grainy * tint_rgb, tint_opacity/100)`. Opacity 0 leaves the grayscale image, 100 gives the full multiply tint; the glow is tinted by the same color.
7. **Glow Group**: `glow = clamp(blurredHighlight, 0, 1) * glow_brightness/50` (50 = 1x, 100 = 2x). Add: `clamp(base + glow*tint, 0, 1)`. Screen: `1 - (1 - base) * (1 - clamp(glow*tint, 0, 1))` per channel.
8. **Matte gate / View**: `out = mix(original_mono, filtered, blurredMatte)`; **View = Matte** outputs the blurred matte alone as grayscale RGB.
9. **Output / Mix**: premultiplied RGBA8; source alpha preserved. **Mix with Original** `k`: `mix(result * alpha, source_premul, k)`; 0 = filtered, 100 = original source.

All numeric constants (B&W weights, highlight threshold 0.5, matte edge width 0.08, grain hashing/softness curve, blur kernel, brightness/gamma scaling) are clean-room approximations because the public documentation does not specify internals. The grain animates with the frame counter even when no other parameter is keyframed. Shared Continuum controls (GPU Rendering, PixelChooser/Mocha, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Night-vision look or blurred glow matte. |
| black_and_white | enum | "Normal" | Normal, Red, Green, Blue, Yellow, Orange | Photographic B&W filter. |
| tint_color | color | "#38ff6e" | - | Night-vision phosphor-green tint. |
| tint_opacity | float | 80 | 0..100 % | Tint strength; 0 = grayscale. |
| glow_blend | enum | "Screen" | Add, Screen | Highlight glow blending. |
| glow_brightness | float | 55 | 0..100 % | Glow gain = value / 50. |
| glow_blur | float | 12 | 0..100 px | 5-tap separable glow blur spacing = value/2; 0 = copy. |
| grain_size | float | 2 | 1..16 px | Grain cell size. |
| grain_amount | float | 35 | 0..100 % | Grain intensity (up to +/-0.5 mono at 100); 0 = early-out. |
| grain_softness | float | 30 | 0..100 % | Blend sharp hash cells (0) to smooth value noise (100). |
| brightness | float | 0 | -100..100 | Adds value/200 before gamma. |
| contrast | float | 10 | -100..100 | Gain 1 + value/100 around 0.5. |
| gamma | float | 0 | -100..100 | Exponent 2^(-value/100); positive lightens. |
| position | float | 0.5 | 0..1 | Matte luma-band centre. |
| range | float | 1 | 0..1 | Matte luma-band half-width. |
| matte_blur | float | 12 | 0..100 px | Separate 5-tap separable matte blur; 0 = copy. |
| mix_with_original | float | 0 | 0..100 % | 0 = result, 100 = source. |

### Inputs

None. The effect uses only the implicit `source` input.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_nv | Default phosphor-green night vision. | green #38ff6e, 80% tint, Screen glow 55, grain 35 size 2 |
| sharp_recon | Fine sharp grain, higher contrast, tight additive glow. | grain size 1/amount 48/soft 10, Add glow 38/blur 6, contrast 26 |
| soft_phosphor | Soft wide glow with smoother grain. | glow 72/blur 24, grain softness 78, tint opacity 74 |
| high_gain | Maximum amplification: lifted gamma, heavy grain, bright glow. | grain 64 size 3, contrast 34, gamma 22, brightness 10, glow 68 |
| amber_ops | Amber tactical-display variant, fine grain. | tint #ffb347, glow 45, grain 30 size 1.5, contrast 16 |
| matte_view | Blurred glow-matte preview. | view Matte, position 0.55, range 0.35, matte_blur 10 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Six stages: `nv_prep` zero texture taps; each active glow blur pass 5 G-channel pass fetches (2 center fetches when `glow_blur = 0`); each active matte blur pass 5 B-channel pass fetches (2 when `matte_blur = 0`); final shader 3 pass fetches (mono, highlight, matte) plus at most 1 `hash3` and 1 `noise2` evaluation for grain when Grain Amount > 0. No loops, buffers, state or extra inputs. Build validation with SDK 1.8.0 `Build.exe --check` and build passes; rendering validation is performed by the suite harness.
