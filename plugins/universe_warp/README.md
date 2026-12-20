# Warp

NinoCut MainFX transition `com.themikudev.mainfx.universe_warp` (clean-room remake of Universe | Transitions | Warp Transition, `help.maxon.net/rg/.../Transitions_warp-transition.html`). Based only on public research notes (`research/parts/redgiant_u08.md`); no third-party source code was used.

## Behavior

Single-shader transition between implicit `source` (clip A) and required image input `to` (clip B). At `completion` 0 the shader returns `source`; at 100 it returns `to`; otherwise:

1. **Timing** - `te = ease(c)` with `animation_curve` (Ease In Out Cubic default, Ease In Out Quintic, Ease Out Cubic, Linear). Dissolve weight `m` is `smoothstep(0,1,clamp((c*100 - dissolve_start)/(dissolve_end - dissolve_start), 0, 1))` (hard step at start if end <= start). Output is `mix(A, B, m)` on premultiplied RGBA.
2. **Warp motion** - `zmax = clamp(scale,100,2000)/100` (maximum zoom magnification); warp centre `w = focus_position * (width,height)` for zoom types or the frame centre for Slide.
   - **Zoom Forward**: sample factor A = `1/(1 + (zmax-1)*te)` (A zooms in toward camera); B = `zmax^(1-te)` (B grows from far/small to identity at `te=1`).
   - **Zoom Backward**: A = `zmax^te` (A recedes/shrinks); B = `1/(1 + (zmax-1)*(1-te))` (B sweeps in from large/zoomed to identity).
   - **Slide**: A sample shifts along motion vector `s = slide_direction` (Right (1,0), Left (-1,0), Down (0,1), Up (0,-1)) by `(te + slide_blur/100*0.5*te) * (width,height)`; B enters from the opposite side by `((1-te) + slide_blur/100*0.5*(1-te))` (identity at `te=1`).
   - **Zoom dispersion (zoom_blur)** - for zoom types the radial factor is multiplied by `1 + 0.3*(zoom_blur/700)*wClip`, approximating z-space blur as extra radial spread.
   - **Rotation** - sample vector around `w` is rotated by `-rotation*te` for A and `-rotation*(te-1)` for B (degrees), so both clips are level at their rest endpoints.
3. **Lens + channel distortion** - With normalized radius `rn = min(hypot(q)/halfDiagonal, 1.5)` and warp amount `wClip` (te for A, 1-te for B):
   - Base radial scale `1 + (0.6*(lens_distortion/100)*rn^2 + 0.2*(radial_blur/100)*rn) * wClip` (Radial Blur approximated as extra edge-weighted radial spread).
   - Per-channel radial scales `1 + 0.6*(ch_distortion/100)*rn*wClip` for R, G and B (negative values pull the channel inward, positive push outward, growing with radius).
   - **Sampling**: each of R, G, B, A is fetched with exactly ONE nearest-neighbour sample at its own distorted coordinate (filter 0, no blur taps); coordinates outside the clip rectangle return 0.

### Clean-room approximations

- Research documents the controls and examples (Transition Type Zoom Forward/Zoom Backward/Slide; Slide Direction; Clip A/B Position; Lens Distortion 10 and 100; Red/Green/Blue Distortion 100/0/-15; Radial Blur 0 and 70; Zoom Blur 10 and 700; Slide Blur; Scale 100..2000 with Zoom Backward reaching 2000% on clip B; Rotation; Animation Curve; Dissolve Start/End; "similar to" presets for slides/swirls) but no formulas, kernels or most defaults.
- **Blur shortcut**: the research says Radial Blur softens distortion toward the focal point, Zoom Blur blurs through z-space and Slide Blur adds lateral blur. Because this clean-room kernel is capped at one nearest sample per channel, those three blur controls are implemented as extra radial (radial/zoom) or lateral (slide) dispersion of that single sample rather than multi-tap accumulation. This approximates the smear qualitatively, not pixel-for-pixel.
- **Channel distortion** is radial about the warp centre and linear in the control value and radius; the research note that -15 moves blue farther than 100 moves red is not reproduced numerically.
- Other clean-room choices: default focus [0.5,0.5], lens 20, zoom_blur 10, scale 500, rotation 0, Ease In Out Cubic, dissolve 0..100, the exact zoom formulas, smoothstep dissolve, and preset values.
- Fuel: at most 4 nearest samples per clip (R, G, B, A) = 8 per pixel mid-transition, zero outside bounds; endpoints cost one bilinear copy.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Transition progress; 0 = source, 100 = to. |
| transition_type | enum | Zoom Forward | Zoom Forward / Zoom Backward / Slide | Warp motion type. |
| slide_direction | enum | Right | Right / Left / Down / Up | Clip A slide direction (Slide only). |
| focus_position | vec2 | [0.5,0.5] | normalized | Zoom/rotation centre (zoom types). |
| lens_distortion | float | 20 | 0..100 | Radial lens distortion. |
| red_distortion / green_distortion / blue_distortion | float | 0 | -100..100 | Per-channel radial offsets. |
| radial_blur | float | 0 | 0..100 | Radial dispersion shortcut (single sample). |
| zoom_blur | float | 10 | 0..700 | Zoom dispersion shortcut (zoom types). |
| slide_blur | float | 0 | 0..100 | Slide dispersion shortcut (Slide only). |
| scale | float | 500 | 100..2000 % | Maximum zoom magnification. |
| rotation | float | 0 | -180..180 deg | Clip rotation during the warp. |
| animation_curve | enum | Ease In Out Cubic | Ease In Out Cubic / Ease In Out Quintic / Ease Out Cubic / Linear | Warp easing. |
| dissolve_start / dissolve_end | float | 0 / 100 | 0..100 % | Dissolve window in Mix completion. |

## Presets

`zoom_forward_swirl`, `zoom_backward_pull` (Scale 2000), `slide_right_clean`, `slide_up_rgb`, `slide_left_swirl`.

## Inputs and output

- Inputs: implicit `source`; `to` (role `image`, required) = clip B.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100 and pass `--effect-input to=shotB.png`.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_warp' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_warp' --out 'D:\fx\ninocut-fx-test\wave5\universe_warp\plugin.wasm' --no-package --json
```

License MIT.
