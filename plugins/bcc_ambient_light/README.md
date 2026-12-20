# BCC+ Ambient Light

NinoCut MainFX effect `com.themikudev.mainfx.bcc_ambient_light` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Ambient Light** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Adds non-directional diffuse light to a scene, raising overall brightness. It introduces neither shadows nor a visible light source. The ambient light is tinted by an optional lighting **Gels** filter and the **Color** picker and scaled by **Brightness**.

### Documented controls (research basis)

The official Continuum documentation lists 4 controls in 1 group: **Brightness** (intensity of the ambient light), **Gels** (preset color filters simulating real-world lighting gels), **Color** (light color picker) and **GPU Rendering** (Default / 16 Bit Float / 32 Bit Float / Disabled). Numeric defaults and ranges are not published in the consulted docs, so the clean-room choices below are exact for this plugin.

### Clean-room formula

1. Input is premultiplied RGBA8. Straight source RGB is recovered with `src = pm / alpha` (0 when alpha = 0).
2. Gel multipliers (index 0..9): None (1, 1, 1), CTB (0.55, 0.78, 1.28), CTO (1.28, 0.82, 0.52), Plus Green (0.62, 1.18, 0.62), Minus Green (1.18, 0.80, 1.18), Red (1.32, 0.34, 0.30), Amber (1.28, 0.96, 0.44), Blue (0.40, 0.55, 1.38), Magenta (1.22, 0.42, 1.10), Cyan (0.40, 1.12, 1.22).
3. Light = `Brightness * GelTint * Color.rgb * Color.a`, additive in straight RGB: `out = clamp(src + Light, 0, 1)`. Positive Brightness lifts the image, negative Brightness darkens it evenly.
4. Output RGB is re-premultiplied by the unchanged source alpha (`outRGB * alpha`); alpha is preserved, so fully transparent pixels stay transparent.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| brightness | float | 0.35 | -2..4 | Effect Controls |
| gels | enum | "None" | None, CTB, CTO, Plus Green, Minus Green, Red, Amber, Blue, Magenta, Cyan | Effect Controls |
| color | color | "#ffffff" | color | Effect Controls |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls |

No extra inputs. All defaults and ranges are clean-room choices.

## Alpha

Alpha is preserved exactly. RGB is adjusted in straight space and re-premultiplied, so transparent areas do not gain ambient light.

## Performance and limits

Single pass, zero texture taps, closed-form per pixel (a few comparisons for the gel), RGBA8 output at source dimensions. Fuel use is minimal; deterministic per pixel and frame. `brightness`, `gels` and `color` are animatable for fades, day-for-night ramps and gel color shifts.

## Approximations

- The official documentation does not publish the numeric gel spectra, defaults or ranges; the gel multipliers and additive model are clean-room approximations, not pixel-identical to Boris FX Continuum.
- `gpu_rendering` is a parity-only enum; NinoCut always executes the deterministic WASM path. Preserve Alpha is inherent (alpha is preserved).

## Presets

`soft_fill`, `warm_cto`, `cool_ctb`, `green_screen`, `night_blue`, `blackout`.

## Build

`Build.exe --dir plugins\bcc_ambient_light --check --json` then `Build.exe --dir plugins\bcc_ambient_light --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
