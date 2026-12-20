# Rowbyte Separate RGB

NinoCut MainFX effect `com.themikudev.mainfx.rowbyte_separate_rgb`. Clean-room remake of the documented **Rowbyte Separate RGB** (TV Distortion Bundle) controls from `research/parts/vendor_rowbyte_b.md`; no vendor source or binaries were used. Official defaults, ranges and internal formulas are unpublished, so every value and formula below is an explicit clean-room definition.

## Function

Processes the Red, Green and Blue channels independently without channel layers or pre-compositions: move, rotate, scale, blur, blend, fade and optically distort each channel, then recombine. Useful for chromatic aberration, prism splits, lens-distortion fringing and selective channel blur.

## Behavior and formulas

Each channel (R, G, B) runs the same pipeline with its own parameter set inside a 3-iteration loop:

1. **Inverse affine transform:** `px = x + tapX - Offset.x`, `py = y + tapY - Offset.y` (output pixel plus blur tap); centered `dx = px - (width-1)/2`, `dy = py - (height-1)/2`; inverse rotation by -Rotate: `rx = dx*cos + dy*sin`, `ry = -dx*sin + dy*cos`; unscale: `tx = cx + rx/scale`, `ty = cy + ry/scale`, where `scale = clamp(Scale/100, 0.01, 4)`. Positive Offset moves that channel right/down; positive Rotation rotates it clockwise on screen about the frame center.
2. **Radial optical distortion:** relative to `dc = Distort Center * (width-1, height-1)`, vector `v = (tx,ty) - dc`, normalized radius `rn = hypot(v)/halfDiagonal`, factor `fac = max(1 + k*(0.85*rn^2 + 0.15), 0.05)` with `k = clamp(Distort, -100, 100)/100`, sample coordinate `q = dc + v*fac`. Positive Distort samples farther from the center at the edges -> barrel/fisheye look (edges pulled inward); negative Distort gives pincushion. Distort acts after the channel affine transform.
3. **Blur:** sigma = `clamp(Blur, 0, 64) * 0.5`. At sigma > 0.01, a 5-tap cross kernel samples at center (weight 0.36), left/right/up/down at ±sigma (weight 0.16 each), normalized by weight sum; at Blur 0 only the center tap is used. Every tap applies the inverse transform + distortion then reads that channel with bilinear filtering and clamp-to-edge wrap. Blur is applied in output space around each pixel (X/Y cross, not an exact separable Gaussian).
4. **Opacity and Blend w/Original:** `processed = sampledChannel * clamp(Opacity,0,100)/100`; `finalChannel = mix(processed, originalChannelAtPixel, clamp(Blend/100,0,1))`. Original channels are the premultiplied source channels at the current pixel.
5. **Recombine:** RGB = final R/G/B; alpha = source alpha. RGB is clamped to [0, alpha] to keep premultiplied RGBA valid. Channel boundaries are clamp-to-edge; boundaries are **not** grown automatically.

## Parameters

All 8 controls exist per channel; replace `<ch>` with `red`, `green` or `blue`.

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `<ch>_offset` | vec2 | [0, 0] px | clamped ±1024 px per axis | <Ch> Channel | X/Y channel offset; positive moves right/down. |
| `<ch>_scale` | float | 100 % | 1..400 | <Ch> Channel | Scale about the frame center. |
| `<ch>_rotation` | float | 0 deg | -180..180 | <Ch> Channel | Clockwise rotation about the frame center (clean-room addition matching the documented rotate capability). |
| `<ch>_blend_original` | float | 0 % | 0..100 | <Ch> Channel | Mix processed channel with original channel. |
| `<ch>_blur` | float | 0 px | 0..64 | <Ch> Channel | Blur amount; sigma = Blur/2, 5-tap cross kernel. |
| `<ch>_opacity` | float | 100 % | 0..100 | <Ch> Channel | Brightness/opacity multiplier of the channel. |
| `<ch>_distort` | float | 0 % | -100..100 | <Ch> Channel | Radial lens distortion; positive barrel, negative pincushion. |
| `<ch>_distort_center` | vec2 | [0.5, 0.5] | clamped 0..1 per axis | <Ch> Channel | Normalized center of optical distortion. |

## Presets

| Preset | Description |
| --- | --- |
| `subtle_chromatic_aberration` | Small red/blue horizontal split with slight scale differences. |
| `prism_rotation` | Opposite red/blue rotations with scaling and radial distortion. |
| `dreamy_channel_blur` | Soft red/blue blur with reduced opacity and partial blend to original. |
| `lens_distortion_split` | Opposite barrel/pincushion distortion on red and blue with offset centers. |
| `rgb_offset_pop` | Bold X/Y RGB split with slightly enlarged blue. |
| `faded_green` | Faded, blurred, slightly shrunk green channel. |
| `zoom_and_rotate_channels` | Green enlarged/rotated clockwise, blue shrunk/counter-rotated, red shifted. |

## Clean-room definition, limits and approximations

- **Defaults/ranges:** not published officially; identity defaults are used (Offset [0,0], Scale 100%, Rotation 0°, Blend 0%, Blur 0, Opacity 100%, Distort 0%, Distort Center [0.5,0.5]). Ranges: Scale 1..400%, Rotation ±180°, Blend/Opacity 0..100%, Blur 0..64 px sigma = Blur/2, Distort ±100%, Distort Center clamped 0..1; Offset vec2 clamped ±1024 px. Rotation is included as an explicit clean-room control because the public overview mentions rotating channels while the parameter table does not list a Rotate control.
- **Approximations:** blur is a compact 5-tap cross with Gaussian-like weights (center 0.36, arms 0.16) applied around each output pixel after the channel mapping, not an exact separable Gaussian; optical distortion is a cubic radial scale clamped at 0.05; bilinear taps clamp at image borders instead of automatically growing boundaries; offset is limited to ±1024 px. Alpha is source alpha; RGB clamped to alpha.
- **Not implemented:** vendor automatic boundary growth, registration watermark, motion blur, undocumented factory presets. **Fidelity:** clean-room approximation, not pixel-identical to Rowbyte.
- **Performance / fuel:** single shader, 3 channel iterations; each channel uses 1 bilinear tap when Blur = 0 or 5 bilinear taps when Blur > 0, so worst case is 15 bilinear source taps per pixel (60 nearest fetch operations internally) plus a few trig/hypot calls per tap. No passes. Early-outs inside the kernel skip zero-weight taps at Blur 0. Budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`; no CLI renders were run in this wave, so validate fuel on target sizes when all three channels blur.
- **Determinism:** stateless, deterministic pure function of pixel and parameters.
