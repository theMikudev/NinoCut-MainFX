# Blur

NinoCut MainFX effect `com.themikudev.mainfx.universe_blur` (Universe by Maxon/Red Giant | Blurs and Glows | Blur, catalog `fx-rg-universe-blur`).

Clean-room NinoCut DSL v3 remake based only on public research notes (`redgiant_u01.md`). No third-party source code was used.

## Behavior

Universe Blur is a high-quality anisotropic blur that can also blur along a line through Angle and radius controls. The NinoCut remake implements it as a rotated, separable Gaussian blur over premultiplied RGBA:

1. **`ub_prep` (rgba32f)** unpremultiplies RGB, optionally applies the Rec.709 inverse OETF (`apply_linear`), and re-premultiplies by alpha.
2. **`ub_blur_u` (rgba32f)** convolves along the rotated width axis `u = (cos a, sin a)` with Gaussian sigma `sigma_u = effective_width / 2`.
3. **`ub_blur_v` (rgba32f)** convolves along the perpendicular height axis `v = (-sin a, cos a)` with sigma `sigma_v = effective_height / 2`.
4. **`shader`** clamps the result to 0..1 and writes premultiplied RGBA8.

### Effective sizes and Proportional

- `blur_width` range 0..2000 (default 20); `blur_height` range 0..500 (default 20).
- With `proportional` on (default): `effective_width = min(blur_width, 500)` and `effective_height = min(blur_width, 500)` — Blur Height is tied to Blur Width and Blur Width only scales to 500, matching the documented behavior.
- With `proportional` off: `effective_width = blur_width` (up to 2000) and `effective_height = blur_height` (up to 500).
- A size of 0 disables that axis; `sigma < 0.005` copies the pass through unchanged, so both sizes 0 is an exact identity.

### Kernel (formula)

Each axis is a single 9-tap **Gauss-Hermite quadrature** of the Gaussian kernel, sampled with bilinear filtering and clamped (edge-replicated) coordinates:

`out(p) = sum_{i=0..8} W_i * in(p + node_i * sqrt(2) * sigma * axis)`

with normalized 9-point nodes/weights (`W_i` sum to 1):
- nodes `±0.723551, ±1.468553, ±2.266581, ±3.190993` (times `sqrt(2)` = offset in sigma units `±1.023256, ±2.076849, ±3.20543, ±4.512747`) and center 0;
- weights `W_0 = 0.406349206`, `W_1 = 0.244097503`, `W_2 = 0.049916407`, `W_3 = 0.002789141`, `W_4 = 0.000022346`.

The two passes together give the full 2D rotated Gaussian covariance with 9 bilinear taps per axis (18 taps in the blur passes plus 1 prep read per pixel), independent of blur size, so fuel stays bounded well inside the 200M/frame budget.

### Angle

`angle` is in degrees (0..360, default 0, wrapped with mod). Positive angles rotate the width axis clockwise in image coordinates (y down). At 0 degrees the width axis is horizontal and the height axis vertical.

### Apply Linear and gamma

When `apply_linear` is on, straight RGB is converted from Rec.709 video gamma to linear light using the inverse Rec.709 OETF before premultiplication and blurring:

`L = V / 4.5` for `V < 0.081`; `L = ((V + 0.099) / 1.099) ^ (1 / 0.45)` otherwise (exponent 2.2222222).

The result is left in linear gamma (it is not re-encoded), which gives the documented less black smearing and brighter overall output. When off, the blur runs directly on the source's video-gamma values.

### Alpha and edge handling

- All passes are premultiplied RGBA. RGB is unpremultiplied only inside `ub_prep` for the optional gamma decode and immediately re-premultiplied, so transparent pixels carry zero RGB and do not bleed color.
- Alpha is blurred together with premultiplied RGB along both axes.
- Out-of-frame taps clamp to the nearest edge pixel (replicate), keeping edge pixels opaque.

### Documented controls vs clean-room choices

Documented by the public Universe Blur help research: the two presets including H Blur, Blur Width (0..2000, or up to 500 when Proportional is on), Blur Height (max 500), Proportional linking Height to Width, Angle rotating the blur direction, Apply Linear converting Rec.709 video gamma to linear gamma (1.0), and the qualitative behavior that Apply Linear reduces black smearing and brightens output.

Not documented in the consulted sources, chosen clean-room here: numeric defaults (width 20, height 20, proportional on, angle 0, apply_linear off), the exact kernel and pixel-size-to-sigma relation (sigma = size/2), Gaussian-Hermite 9-tap quadrature approximation, alpha/edge handling, and the fact that linear output is not re-encoded. Universe documents two built-in presets (including H Blur); this plugin exposes five named presets covering those looks.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_width | float | 20 | 0..2000 (px) | Horizontal blur extent (Gaussian sigma = width/2). Capped at 500 while Proportional is on; up to 2000 when off. |
| blur_height | float | 20 | 0..500 (px) | Vertical blur extent (Gaussian sigma = height/2), max 500. Tied to Blur Width while Proportional is on. |
| proportional | bool | true | bool | Links Blur Height to Blur Width; Blur Width is then limited to 500. |
| angle | float | 0 | 0..360 (degrees) | Rotates the blur axis pair around the image plane. |
| apply_linear | bool | false | bool | Converts Rec.709 video gamma to linear (1.0) before blurring; output stays linear (less black smearing, brighter overall). |

## Presets

| Preset | Description |
| --- | --- |
| `h_blur` | Horizontal-only blur for a blurred-vision look (documented H Blur preset): width 120, height 0, proportional off. |
| `soft_focus` | Default isotropic softening: width 20, height 20, proportional on. |
| `heavy_blur` | Strong isotropic blur: width 200, height 200, proportional on. |
| `angled_line` | Blur along a 35-degree line: width 120, height 0, proportional off, angle 35. |
| `linear_light` | Width 80, height 80, proportional on, apply_linear on. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_blur' --json
```

License MIT. Original NinoCut DSL v3 implementation.
