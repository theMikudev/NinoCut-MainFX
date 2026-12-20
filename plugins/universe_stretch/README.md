# Stretch

NinoCut MainFX transition `com.themikudev.mainfx.universe_stretch` (clean-room remake of Universe | Transitions | Stretch, `help.maxon.net/rg/.../Transitions_stretch.html`). Based only on public research notes (`research/parts/redgiant_u08.md`); no third-party source code was used.

## Behavior

Single-shader transition between implicit `source` (clip A) and required image input `to` (clip B). At `completion` 0 the shader returns `source`; at 100 it returns `to`; otherwise:

1. **Easing** - `te = ease(completion)` using `animation_curve`: Ease In Out Quintic (default), Ease In Out Cubic, Ease Out Quintic or Linear.
2. **Dissolve window** - With `ds = dissolve_start`, `de = dissolve_end` (percent of Mix progress `c*100`): `m = clamp((c*100 - ds)/(de - ds), 0, 1)`; if `de <= ds` the mix is a hard step at `ds`. The clips are blended by `m`.
3. **Stretch / contract geometry** - Axis vector `a` and extent `ext`: Up (0,-1) / height, Down (0,1) / height, Left (-1,0) / width, Right (1,0) / width. With signed axis coordinate `q = (p - centre) . a`:
   - Clip A sample: `qA = te * 0.55 * ext + q / (1 + (0.6 + 0.2*stretch) * te)`, mapped back along `a` (clip A stretches along the axis and slides out in the +a direction).
   - Clip B sample: `qB = -(1-te) * 0.35 * ext + q / (1 + (0.8 + 0.25*stretch) * (1-te))` (clip B starts larger/stretched and contracts to exact identity at `te = 1`).
   - Samples outside the clip rectangle contribute zero.
4. **Blur (locked to Dissolve Start/End)** - `sigma = 0.25 * blur * sin(pi * m)` pixels along the axis, so blur is zero before Dissolve Start, peaks at the middle of the dissolve window and is zero at Dissolve End. When sigma > 0.005 a 9-point Gauss-Hermite directional kernel (offsets 0, +/-1.0233, +/-2.0768, +/-3.2054, +/-4.5127 sigma, weights summing to 1) is applied to both clips; otherwise single bilinear samples are used.
5. **Exposure Boost** - `gain = 1 + exposure_boost * sin(pi * c)` is applied to the mixed premultiplied RGB, peaking at 50% progress; then clamped to RGBA8.

### Clean-room approximations

- Research documents the controls (Animation Curve default Ease In Out Quintic; Direction Up/Down/Left/Right; Blur 0..100, examples 30 and 100; Stretch 0..10, default 0, examples 0/3/6; Exposure Boost, example 11 goes white mid-transition; Dissolve Start/End as percentages, example Dissolve End 80%) but no formulas or exact stretch geometry. The axis sample mapping, stretch factors 0.6/0.2 and 0.8/0.25, slide fractions 0.55/0.35, sigma scale 0.25 px/unit, 9-tap kernel, default direction Right, default blur 0 and exposure formula are original clean-room choices.
- Blur is applied after the stretch/contract warp on both clips, and mixing happens after blurring; alpha is blurred and mixed with RGB but not exposed.
- Fuel: blur active costs 9 taps x 2 clips x 4 channels = 72 bilinear reads/pixel; when blur is 0 or the dissolve sits at its endpoints (m = 0 or 1) only 2 bilinear samples per pixel are taken; completion 0/100 cost one copy.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Transition progress; 0 = source, 100 = to. |
| animation_curve | enum | Ease In Out Quintic | Ease In Out Quintic / Ease In Out Cubic / Ease Out Quintic / Linear | Motion easing. |
| direction | enum | Right | Up / Down / Left / Right | Stretch axis and direction. |
| blur | float | 0 | 0..100 | Directional blur inside the dissolve window. |
| stretch | float | 0 | 0..10 | Extra stretch beyond the default motion. |
| exposure_boost | float | 0 | 0..20 | Mid-transition brightness burst. |
| dissolve_start | float | 0 | 0..100 % | Mix percentage where dissolve/blur start. |
| dissolve_end | float | 100 | 0..100 % | Mix percentage where dissolve/blur end. |

## Presets

`stretch_right`, `stretch_left_burn`, `stretch_up_soft`, `stretch_down_max` (documented maximum examples blur 100, stretch 6, exposure 11), `quick_linear`.

## Inputs and output

- Inputs: implicit `source`; `to` (role `image`, required) = clip B.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100 and pass `--effect-input to=shotB.png`.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_stretch' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_stretch' --out 'D:\fx\ninocut-fx-test\wave5\universe_stretch\plugin.wasm' --no-package --json
```

License MIT.
