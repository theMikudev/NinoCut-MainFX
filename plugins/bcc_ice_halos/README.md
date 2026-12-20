# BCC Ice Halos

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ice_halos` - a clean-room remake of the documented Boris FX Continuum 2027 **BCC+ Ice Halos** (category BCC Lights), implemented only from public research notes (`research/parts/third_continuum.md`) and the published control list. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Produces atmospheric ice-crystal halo effects: circles around the sun or moon and a web of arcing halos across the sky. **Position**, **Scale X / Scale Y / Gang Scale** and **Sun Altitude** place and choose the pattern; **Brightness**, **Displacement**, **Blur** and **Add / Screen Blend** shape the light. **Halo Group Blend** adds the halo to the whole image (**Halo Only**) or only inside the extracted source matte (**Matte**); the **Matte Group** selects the matte via **Extract On**, **Position**, **Range** and **Blur**. **Halo Under Source**, **Mix with Original** and **View** (Output, Matte, Halo) finish the composite.

### Documented controls (research basis)

The research notes list 31 controls/notes in 5 groups: **Effect controls** - View (Output, Matte, Halo); **The Light Group** - Blend (Add, Screen), Brightness, Displacement, Blur; **The Halo Group** - Blend (Halo Only, Matte), Sun Altitude, Position, Scale X, Scale Y, Gang Scale; **The Matte Group** - Extract On (Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow), Position, Range, Blur; **The Alpha Group** - Halo Under Source, GPU Rendering. Defaults, ranges, Sun Altitude patterns and formulas are not published in the notes; every numeric default, range, halo geometry, matte law and preset below is an explicit clean-room choice. `mix_with_original` is added as the shared clean-room BCC control; `gpu_rendering` is parity-only.

### Clean-room formulas and defaults

1. **Matte extraction** (`ih_matte`, rgba32f). Straight source RGB/alpha are unpremultiplied. Value `v` by Extract On: Luminance (Rec.709), Hue (HSV hue 0..1; circular distance x2), Saturation (HSV S), Average `(r+g+b)/3`, Red/Green/Blue, Cyan `(1-r)*0.5*(g+b)`, Magenta `(1-g)*0.5*(r+b)`, Yellow `(1-b)*0.5*(r+g)`. Difference `d = |v - Position/100|`; width `w = max(Range/100, 0.001)`; matte `m = 1 - smoothstep(0.5w, 0.5w + 0.05, d)`. Range controls how wide a band around Position is accepted.
2. **Matte Blur** (`ih_matte_h`, `ih_matte_v`, rgba32f). Separable single-channel 3-tap Gaussian (0.25/0.50/0.25) using nearest pass taps at offsets `±sigma*sqrt(2)` with `sigma = MatteBlur/2` px; passes copy through with a zero-offset tap when sigma <= 0.25 px.
3. **Coordinates and weights.** Position `C = position*(W,H)`, scaled radius `R = max(min(W,H)*0.5*ScaleX/100, 1)`, vertical anisotropy `ys = ScaleY/ScaleX` (or ScaleY = ScaleX when Gang Scale is on). Halo point `(qx, qy) = ((x-Cx)/R, (y-Cy)/(R*ys))`, radius `q = hypot(qx,qy)`. Altitude `a = SunAltitude/90`; low weight `L = 1-smoothstep(0,0.55,a)`, mid `M = exp(-0.5*((a-0.45)/0.27)^2)`, high `H = smoothstep(0.55,0.95,a)`. Profile width `w = clamp((1.5 + Blur*0.35)/R, 0.004, 0.35)`; every profile is `gauss(u) = exp(-0.5u^2)`. Halo Blur is analytic and needs no passes.
4. **22 degree ring**: radius 1, width w, chromatic shift `0.55w` (R at `1-0.55w`, G at 1, B at `1+0.55w`), weight `(0.46 + 0.24M + 0.08H)*0.90`.
5. **46 degree ring**: radius 2.0909, width 1.55w, shift `0.45*1.55w`, weight `0.22 + 0.10M + 0.05H`.
6. **Sun dogs**: folded `|qx|` pair centred near 1, sigma `0.048+3w` by `0.13+4.5w`, chromatic shift `0.030+1.2w`, weight `0.28 + 1.05L`.
7. **Upper tangent arc**: angle `phi = acos(clamp(-qy/max(q,eps),-1,1))` from top; arc radius `1 + 0.17*(1-cos(phi))`, angular window `smoothstep(0,0.08,-qy)*gauss(phi/0.62)`, width 1.45w, shift 0.40 width, weight `0.10 + 0.85M + 0.06L`.
8. **Circumzenithal arc**: circle centre `(0,-2.05)`, radius 0.55, bottom-half window `smoothstep(0,0.15,qy+2.05)*gauss(qx/0.36)`, width 1.45w, chromatic shift 0.95 width, weight `0.12 + H + 0.05M`.
9. **Parhelic circle** (horizontal line, width `0.020+1.2w`, weight `0.42L`) and **light pillar** (vertical streak, width `0.028+2.2w`, `exp(-|qy|*0.72)`, weight `0.52L+0.05`).
10. **Displacement**. When Displacement > 0, four premultiplied-luma neighbours give `gx,gy`; the sampled halo point is shifted by `-(gx,gy) * Displacement * 0.6` px so the halo bends around bright contours. At 0 the extra taps are skipped.
11. **Mask, brightness and views.** Halo Group Blend = Matte multiplies the halo by the blurred matte. Brightness/100 scales all channels; alpha coverage `aH = clamp(max(haloRGB),0,1)`. View = Matte outputs the blurred matte * source alpha; View = Halo outputs premultiplied halo RGB with alpha aH.
12. **Output composite.** Halo straight color = clamped halo / aH. Front: Add `src+halo` or Screen, alpha `outA = srcA + aH*(1-srcA)`. Behind: premultiplied `srcStraight*srcA + haloPremult*(1-srcA)`, alpha outA. Halo Under Source U/100 interpolates premultiplied front/behind, divides by outA. Mix with Original mx/100 blends straight color toward source and alpha toward srcA; output is premultiplied RGBA8. At U = 100 on opaque source the halo is hidden behind the source; at mx = 100 the original is restored.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Halo | Effect controls |
| blend_mode | enum | Screen | Add, Screen | The Light Group |
| brightness | float | 110 | 0..500 (%) | The Light Group |
| displacement | float | 0 | 0..100 (%) | The Light Group |
| halo_blur | float | 12 | 0..100 (px) | The Light Group |
| halo_blend | enum | Halo Only | Halo Only, Matte | The Halo Group |
| sun_altitude | float | 25 | 0..90 (degrees) | The Halo Group |
| position | vec2 | [0.5, 0.56] | normalized | The Halo Group |
| scale_x | float | 70 | 10..400 (%) | The Halo Group |
| scale_y | float | 70 | 10..400 (%) | The Halo Group |
| gang_scale | bool | true | bool | The Halo Group |
| extract_on | enum | Luminance | Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow | The Matte Group |
| matte_position | float | 50 | 0..100 (%) | The Matte Group |
| matte_range | float | 50 | 0..100 (%) | The Matte Group |
| matte_blur | float | 8 | 0..100 (px) | The Matte Group |
| halo_under_source | float | 0 | 0..100 (%) | The Alpha Group |
| mix_with_original | float | 0 | 0..100 (%) | The Alpha Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | The Alpha Group |

No extra inputs.

## Presets

`arctic_sun`, `low_sun_dogs`, `zenith_smile`, `moon_ring`, `cyan_ice_crown`, `halo_only`, `frozen_mist`, `matte_luminance`.

## Alpha

Input/output are premultiplied RGBA8 at source dimensions. Output view composes the halo in front or behind the source and outputs premultiplied RGB with alpha `srcA + aH*(1-srcA)` (reduced by Mix with Original). Matte view outputs grayscale matte premultiplied by source alpha. Halo view outputs premultiplied halo RGB with alpha = strongest channel.

## Fuel and limits

Three rgba32f matte passes plus shader (limit 8). `ih_matte` uses 4 source channel reads; matte blur passes use 3 nearest red-channel taps per axis and copy through with one zero-offset tap when sigma <= 0.25 px (Matte Blur <= 0.5 px); shader reads the 4 centre source channels + 1 nearest matte sample, plus 12 source channel reads (4 neighbours x 3) only when Displacement > 0.01. Halo geometry is closed-form with no loops, buffers, state or extra inputs. Designed for the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + pixels*1024)`; fuel was not measured in a render because this wave used build-only validation (no CLI renders were run).

## Approximations

- Halo geometry (ring radii, chromatic offsets, sun-dog lobes, tangent-arc radius law, circumzenithal circle placement, pillar/parhelic shapes, altitude weight curves), the extraction matte law and color-strength formulas for Cyan/Magenta/Yellow are clean-room models based on the documented descriptions, not the real BCC optical simulation.
- Blur is folded analytically into halo profile width; Displacement shifts the evaluation point by the local luminance gradient rather than simulating refraction.
- Source matte blur is a separable 3-tap Gaussian; `gpu_rendering` is parity-only; `mix_with_original` is a shared-control addition. Results are not pixel-identical to Boris FX Continuum.

## Build

`Build.exe --dir plugins\bcc_ice_halos --check --json` then `Build.exe --dir plugins\bcc_ice_halos --out D:\fx\ninocut-fx-test\wave9\bcc_ice_halos\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
