# BCC+ Directional Blur

Clean-room NinoCut remake of the documented **BCC+ Directional Blur** effect (Boris FX Continuum 2027, category BCC Blur), implemented as a single-pass v3 shader using only public documentation of the controls. The official documentation lists the controls and their intent but not the internal formulas, ranges, defaults or kernel weights; those are clean-room choices of this plugin and are marked as such below.

## Behavior

Blurs the premultiplied RGBA source along a line through each pixel. The line is oriented by **Direction** and has total length **Blur**, stretched independently along X and Y by **Blur X** / **Blur Y** and per channel by **Blur Red / Green / Blue / Alpha**. Each output channel is a weighted average of bilinear taps along its own blur vector, then optionally blended with the original with **Mix with Original**.

## Formulas

- Direction: theta = radians(direction); dx = cos(theta), dy = sin(theta). Image coordinates have y pointing down, so positive angles rotate clockwise from +X; 0 is horizontal, 90 is vertical. The kernel is symmetric about the pixel, so theta and theta + 180 are identical.
- Per-channel blur vector (full extent in pixels):
  - ex_c = dx * blur * blur_x * m_c
  - ey_c = dy * blur * blur_y * m_c
  - m_c is blur_red / blur_green / blur_blue / blur_alpha for R / G / B / A.
- Normalized tap parameter t_k = (k + 0.5) / N - 0.5 for k = 0..N-1, so t spans [-0.5, +0.5] and qx = x + ex_c * t_k, qy = y + ey_c * t_k.
- Tap counts N: Box 7, Pyramid 7, Pyramid Smoother 9, Gaussian 11 (at most 11 tap positions, 44 bilinear channel fetches per pixel).
- Unnormalized weights w(t):
  - Box: w = 1
  - Pyramid: w = max(1 - 2|t|, 0) (triangular)
  - Pyramid Smoother: w = clamp((0.5 - |t|) / 0.25, 0, 1) (trapezoid: flat top for |t| <= 0.25, linear falloff to 0 at |t| = 0.5; models an extra smoothing pass over the pyramid)
  - Gaussian: w = exp(-18 t^2) (sigma = 1/6, so the +/-0.5 blur extent spans +/-3 sigma)
- Output per channel: filtered_c = sum_k(w_k * sample_c(qx_k, qy_k)) / sum_k(w_k). Weights are always normalized over all taps.
- Mix with Original: out_c = mix(source_c, filtered_c, mix_with_original), evaluated on premultiplied RGBA.
- When blur * axis * channel extent is zero for all channels (for example blur = 0 or blur_x = blur_y = 0 for a cardinal direction), the kernel collapses and the source pixel is returned unchanged.

## Edge modes

- Transparent: taps whose coordinates lie outside [-0.5, width - 0.5] x [-0.5, height - 0.5] contribute zero premultiplied RGBA, while normalization still includes their weights, so the frame border fades toward transparent. Inside taps use clamped bilinear sampling.
- Repeat: host bilinear wrap = repeat (wrap 1), edge pixels repeat.
- Reflect: host bilinear wrap = mirror (wrap 2), pixels mirror back into the frame.

## Alpha and premultiplication

Input and output are premultiplied RGBA8. RGB and alpha are filtered in premultiplied space; with equal channel multipliers the convex weighted average preserves RGB <= alpha. Because per-channel multipliers can differ (by design), the final RGB channels are clamped to [0, out_alpha] so the output stays valid premultiplied RGBA. Note that when Blur X != Blur Y the x/y component scaling changes the effective line angle from Direction, and at a cardinal direction the perpendicular axis multiplier has no component to scale (for example Blur Y has no effect at Direction 0).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| direction | float | 0 | -360..360 (degrees) | Angle of the blur axis in degrees, measured clockwise from +X in image coordinates (y down): 0 is horizontal, 90 is vertical. The kernel is symmetric, so +180 and -180 match 0. Clean-room default 0; official defaults are not documented. |
| blur_quality | enum | "Gaussian" | Box, Pyramid, Pyramid Smoother, Gaussian | Kernel style: Box (equal-weight line samples, fastest look), Pyramid (triangular weights), Pyramid Smoother (trapezoidal weights, closer to Gaussian), Gaussian (sampled Gaussian weights, smoothest). Clean-room default Gaussian. |
| blur | float | 10 | 0..100 (px) | Main blur amount: full extent of the blur line in pixels (taps span +/- blur/2 along the blur axis, scaled by Blur X/Y and the channel multipliers). Clean-room default 10; capped at 100 px for bounded sampling. |
| blur_x | float | 1 | 0..4 (x) | Horizontal-axis (X) scale on the blur vector: x offset = cos(direction) * blur * blur_x * channel_multiplier * t. Clean-room default 1. |
| blur_y | float | 1 | 0..4 (x) | Vertical-axis (Y) scale on the blur vector: y offset = sin(direction) * blur * blur_y * channel_multiplier * t. Clean-room default 1. |
| blur_red | float | 1 | 0..4 (x) | Independent blur amount multiplier for the red channel. Clean-room default 1. |
| blur_green | float | 1 | 0..4 (x) | Independent blur amount multiplier for the green channel. Clean-room default 1. |
| blur_blue | float | 1 | 0..4 (x) | Independent blur amount multiplier for the blue channel. Clean-room default 1. |
| blur_alpha | float | 1 | 0..4 (x) | Independent blur amount multiplier for the alpha channel. Clean-room default 1. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | How taps beyond the frame edge are handled: Transparent (outside samples contribute zero, so edges fade toward transparent), Repeat (edge pixels repeat; host wrap=repeat), Reflect (pixels mirror back; host wrap=mirror). Clean-room default Repeat. |
| mix_with_original | float | 1 | 0..1 | Blend between the unfiltered source (0) and the fully filtered image (1). Clean-room convention and default 1 (fully filtered); official slider direction is not documented. |
| allow_resizing | bool | false | bool | Documented as Adobe After Effects only (automatic layer resize to avoid cropping). Accepted for control parity; no-op in NinoCut because effect output dimensions are always the same as the source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented renderer selection (Default / 16 Bit Float / 32 Bit Float / Disabled CPU). Accepted for control parity; no visual effect in NinoCut, which always evaluates this shader in f32 and outputs RGBA8. |

## Defaults (clean-room choices)

direction = 0 deg, blur_quality = Gaussian, blur = 10 px, blur_x = 1, blur_y = 1, blur_red = blur_green = blur_blue = blur_alpha = 1, edge_mode = Repeat, mix_with_original = 1 (fully filtered), allow_resizing = false, gpu_rendering = Default. The consulted official page does not state numeric defaults or ranges.

## Caps, approximations and host-only controls

- Blur is clamped to 0..100 px, Blur X/Y and channel multipliers to 0..4, Mix with Original to 0..1, Direction to -360..360 deg.
- Tap counts are fixed per quality (7 / 7 / 9 / 11). Blur extents larger than the tap spacing can alias or band; Pyramid Smoother is a trapezoid approximation of a pyramid plus smoothing pass, and Gaussian is a sampled truncated Gaussian.
- Allow Resizing is documented as After Effects only; it is accepted but is a no-op here because NinoCut plugin output dimensions are always "same".
- GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled) selects the official renderer/CPU path; in NinoCut it is accepted for control parity and has no visual effect (shader math is f32, output is RGBA8).
- No extra inputs are required; the effect reads only "source".

## Presets

- horizontal_streak: Gaussian, Direction 0, Blur 24, Blur X 1.25, Repeat.
- vertical_motion: Pyramid Smoother, Direction 90, Blur 20, Blur Y 1.25, Reflect.
- diagonal_soft: Gaussian, Direction 45, Blur 32, Repeat.
- box_fast: Box, Direction 0, Blur 16, Transparent.
- pyramid_fast: Pyramid, Direction 135, Blur 18, Repeat.
- channel_split: Gaussian, Direction 0, Blur 24, per-channel multipliers R 1.5 / G 1 / B 0.5 / A 1.2.
- soft_mix: Gaussian, Direction 15, Blur 12, Mix with Original 0.5.
