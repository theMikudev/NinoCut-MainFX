# Swish Pan

NinoCut MainFX transition `com.themikudev.mainfx.universe_swish_pan` (clean-room remake of Universe | Transitions | Swish Pan, `help.maxon.net/rg/.../Transitions_swish-pan.html`). Based only on public research notes (`research/parts/redgiant_u08.md`); no third-party source code was used.

## Behavior

Single-shader transition between implicit `source` (clip A) and required image input `to` (clip B). At `completion` 0 the shader returns `source`; at 100 it returns `to`; otherwise:

1. **Easing** - `animation` maps progress `c` to eased travel `te`: Ease In Out Cubic (default), Ease In Out Quintic, Linear, or Ease Out Cubic. The blur/exposure envelope is `e = sin(pi * c)`.
2. **Pan motion** - Direction vector `d` and axis extent `ext` (width for Left/Right, height for Up/Down):
   - Right = (1, 0): clip B enters from the right edge (sampled at `x - ext*(1-te)`); clip A exits to the left (sampled at `x + ext*te`).
   - Left = (-1, 0), Down = (0, 1) (B enters from the bottom), Up = (0, -1) (B enters from the top).
   - Samples outside the clip rectangle contribute zero, so each layer leaves/enters the frame cleanly through the edge.
3. **Maximum Blur** - When `sigma = 0.25 * maximum_blur * e` > 0.005, both clips are convolved along the pan axis with a 9-point Gauss-Hermite kernel (offsets 0, +/-1.0233, +/-2.0768, +/-3.2054, +/-4.5127 sigma; weights sum to 1), bilinear sampled. Otherwise a single center sample per clip is used.
4. **Exposure Boost** - `gain = max(1 + (exposure_boost - 1) * e, 0)` multiplies premultiplied RGB of both clips (default 1 = neutral; 0 reaches black at midpoint; 5 reaches 5x).
5. **Background compositing** - The background colour is premultiplied by `background_opacity/100`; compositing order is background, then clip A over it, then clip B over that (premultiplied "over"), clamped to RGBA8.

### Clean-room approximations

- Research documents the controls (Right/Left/Down/Up; Maximum Blur compared at 10 and 70; Exposure Boost default 1.0, compared at 0 and 5; Background colour + opacity transparent at 0; Ease In Out Cubic default; four direction presets) but no formulas, pan timing, blur kernel or background default. The exact slide mapping, direction naming (side the incoming clip enters from), 0.25 px-per-unit sigma, Gauss-Hermite 9-tap kernel, envelope formulas, default background (#000000 at 100% opacity) and preset values are original clean-room choices.
- "Background Opacity" defaulting to 100% is a clean-room choice so the background colour is visible out of the box; set it to 0 for transparent gaps.
- Fuel: when blur is active the kernel costs 9 taps x 2 clips x 4 channels = 72 bilinear reads per pixel (zero for taps outside the clip), plus a few compositing ops; the endpoints cost one copy. Blur=0 or exact endpoints reduce this to 2 or 1 samples.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Transition progress; 0 = source, 100 = to. |
| direction | enum | Right | Right / Left / Down / Up | Side the incoming clip enters from. |
| animation | enum | Ease In Out Cubic | Ease In Out Cubic / Ease In Out Quintic / Linear / Ease Out Cubic | Pan easing. |
| maximum_blur | float | 40 | 0..100 | Peak directional blur along the pan axis. |
| exposure_boost | float | 1 | 0..5 | Mid-transition gain (1 neutral). |
| background | color | #000000 | color | Fill colour for uncovered areas. |
| background_opacity | float | 100 | 0..100 % | Background opacity (0 = transparent). |

## Presets

`pan_right`, `pan_left`, `pan_down`, `pan_up` (the four documented direction presets), `bright_whip` (blur 70, exposure 3, warm background), `light_leak` (blur 10, exposure 1.5, translucent orange background).

## Inputs and output

- Inputs: implicit `source`; `to` (role `image`, required) = clip B.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100 and pass `--effect-input to=shotB.png`.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_swish_pan' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_swish_pan' --out 'D:\fx\ninocut-fx-test\wave5\universe_swish_pan\plugin.wasm' --no-package --json
```

License MIT.
