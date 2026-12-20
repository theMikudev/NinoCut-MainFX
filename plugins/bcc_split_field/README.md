# BCC Split Field

NinoCut MainFX effect `com.themikudev.mainfx.bcc_split_field` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Split Field** (BCC Optical Diffusion), implemented from the public control descriptions in `research/docs/bcc/bcc-split-field.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Single-input optical diffusion effect that divides the frame with a positionable, rotatable, blurred line: one side stays in focus, the other side is defocused. Output is premultiplied RGBA8 at source dimensions; source alpha is preserved.

1. **Split line geometry.** The line passes through `position` (normalized layer coordinates) and has normal `(cos(rotation), sin(rotation))` in pixel space, so `rotation = 0` is a vertical line with the blurred side on the right and positive angles rotate the normal clockwise on screen. The signed distance `s` (pixels) of each pixel centre to the line drives the split mask.
2. **Blur (split edge).** `split_blur` sets the softness of the transition between the sharp and blurred sides: `mask = smoothstep(-hw, hw, s)` with half-width `hw = 0.5 + 0.08 x min(W,H) x split_blur/100` pixels. At 0 the edge is a crisp 1-pixel anti-aliased line.
3. **Anisotropic defocus.** `blur_x` and `blur_y` set the defocus reach on the blurred side: kernel radius `0.09 x min(W,H) x value/100` pixels per axis. `blur_gang` (default on) makes Blur Y follow Blur X. The blurred side is a 3x3 binomial (1-2-1 separable) bilinear sample of the premultiplied source, then unpremultiplied. Pixels with `mask <= 0` or zero radius skip the kernel entirely.
4. **Composite.** Straight sharp and defocused colours are blended by the split mask, then mixed with the original source by `mix_with_original` (100 = exact source early-out), and re-premultiplied by the blended alpha.
5. **Diagnostic Split view.** `view = Split` outputs the split gradient as grayscale times source alpha (white = blurred side, black = in-focus side), ignoring Mix with Original.

### Clean-room approximations and limitations

- Official documentation lists the controls but publishes no defaults, ranges or formulas. The defaults (blur 30/30, split blur 15), bounds, kernel size, normalization and edge mappings are clean-room choices.
- The blur is a fixed small 3x3 binomial kernel scaled by `blur_x`/`blur_y` (up to roughly +/-9% of the short frame side) rather than an iterative multi-pass lens blur; this keeps fuel bounded at 9 bilinear taps per blurred pixel.
- The `Blur X` / `Blur Y` / `Blur Gang` controls are implemented as explicit parameters (the official docs list them under View with an apparent typo).
- Continuum shared host controls (Mocha, Pixel Chooser, Compare Mode, GPU Rendering) are omitted or accepted as no-op enum values.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `view` | enum | Output | Output, Split | Effect controls | Final composite or diagnostic split gradient. |
| `blur_x` | float | 30 | 0..100 percent | Split Group | Horizontal defocus reach. |
| `blur_y` | float | 30 | 0..100 percent | Split Group | Vertical defocus reach (follows X when ganged). |
| `blur_gang` | bool | true | bool | Split Group | Link Blur Y to Blur X. |
| `position` | vec2 | [0.5, 0.5] | normalized XY | Split Group | Point the split line passes through. |
| `rotation` | float | 0 | -180..180 degrees | Split Group | Rotation of the split line. |
| `split_blur` | float | 15 | 0..100 percent | Split Group | Softness/blur of the split transition edge. |
| `mix_with_original` | float | 0 | 0..100 percent | Effect controls | Blend back to original source. |
| `gpu_rendering` | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | No-op rendering preference. |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output `rgba8`, dimensions `same` as source.

## Presets

Seven presets: `soft_half`, `diagonal_dream`, `tight_portrait`, `horizon_focus`, `heavy_defocus`, `split_matte` (Split view), `subtle_tilt`.

## Fuel and performance

Single pass, no buffers/passes. In-focus pixels use the implicit source pixel only; blurred-side pixels add at most 9 bilinear taps (3x3 nested loop) when the mask is positive and the blur radius is non-zero. The split mask is analytic (cos/sin/smoothstep). Deterministic and comfortably inside the host fuel budget (200M base + 1024 per source pixel).

## Build

```pwsh
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_split_field' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_split_field' --out 'D:\fx\ninocut-fx-test\wave22\bcc_split_field\plugin.wasm' --no-package --json
```

MIT License.
