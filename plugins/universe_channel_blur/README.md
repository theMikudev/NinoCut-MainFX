# Channel Blur

NinoCut MainFX transition `com.themikudev.mainfx.universe_channel_blur` (clean-room remake of Universe | Transitions | Channel Blur, `help.maxon.net/rg/.../Transitions_channel-blur.html`). Built only from public research notes (`research/parts/redgiant_u06.md`); no third-party source code was used.

## Behavior

Two inputs: implicit `source` (clip A) and required image input `to` (clip B). `completion` 0..100 drives the transition; 0% copies `source`, 100% copies `to` exactly (all passes short-circuit at both endpoints).

1. **`cb_blur` (rgba32f)** - For each channel (R, G, B, and A with the largest channel sigma) computes a 1D directional Gauss-Hermite blur along `blur_angle` for both clips and blends them by `completion`.
   - Sigma per channel: `clamp(channel_blur * max(min(w,h)*0.01, 1) * (2^blur_main - 1) * sin(pi*c), 0, max(min(w,h)*0.25, 1))` pixels. A channel with sigma <= 0.005 uses only its center sample.
   - Kernel: 9-point Gauss-Hermite quadrature (offsets 0, +/-1.023256, +/-2.076848, +/-3.205429, +/-4.512746 sigma; weights 0.406349, 0.244098, 0.049916, 0.002789, 0.000022) with bilinear clamped sampling.
   - `dolly` zooms only the outgoing `source` clip about the frame center by `1 + 0.5 * (dolly/100) * sin(pi*c)` (up to 1.5x); `to` stays fixed.
2. **`cb_boost` (rgba32f)** - Applies Brightness Boost (multiplier `1 + 4 * brightness_boost * sin(pi*c)`) and Contrast Boost (factor `1 + contrast_boost * sin(pi*c)` around 0.5) to premultiplied RGB.
3. **`shader`** - Applies the auxiliary Soften blur (5-tap cross: center 0.36, axial 0.16 at radius `0.75 * soften * sin(pi*c)` pixels, bilinear) to the boosted pass and clamps to RGBA8.

### Clean-room approximations

- The research documents the controls and qualitative look (exponential Blur Main 0..10, Blur Angle default 45, example channel values 5 and 10, boost, soften, dolly bringing clip A closer) but not formulas, defaults beyond Blur Angle, or kernel. Sigma mapping, Gauss-Hermite taps, channel/alpha handling, endpoint ratio, boost/contrast formulas, soften 5-tap kernel and Dolly 1.5x cap are original clean-room choices.
- Alpha is blurred with the largest active channel sigma so premultiplied RGB does not fringe; boost/contrast operate on premultiplied RGB only.
- Fuel: mid-transition with all three channels active uses 4 channels x 9 taps x 2 images = 72 bilinear reads plus 1 boost read and 5 soften reads per pixel; inactive channels cost one read each. Endpoints cost a single copy.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Transition progress; 0 = source, 100 = to. |
| blur_main | float | 1 | 0..10 | Exponential channel blur scale; 0 disables channel blurs. |
| blur_angle | float | 45 | 0..360 deg | Streak direction in image coordinates. |
| red_blur / green_blur / blue_blur | float | 0 | 0..10 | Per-channel directional blur amounts. |
| brightness_boost | float | 0 | 0..2 | Mid-transition exposure boost. |
| contrast_boost | float | 0 | 0..2 | Mid-transition contrast boost. |
| soften | float | 0 | 0..10 | Auxiliary cross blur for harsh edges. |
| dolly | float | 0 | 0..100 | Z push-in on the outgoing clip only. |

## Presets

`cyan_streaks` (blue/green 45-degree streaks), `warm_wash` (red streaks, 130 degrees, gentle dolly), `rgb_split_smear` (chromatic channel smear), `soft_dolly` (soften + dolly), `clean_soften` (soften only).

## Inputs and output

- Inputs: implicit `source`; `to` (role `image`, required) = clip B.
- Output: `rgba8`, same dimensions as the source. Animate `completion` 0 -> 100 across the transition; supply `--effect-input to=shotB.png`.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_channel_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_channel_blur' --out 'D:\fx\ninocut-fx-test\wave5\universe_channel_blur\plugin.wasm' --no-package --json
```

License MIT.
