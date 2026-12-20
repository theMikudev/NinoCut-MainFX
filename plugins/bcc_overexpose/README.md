# BCC Overexpose

NinoCut MainFX effect `com.themikudev.mainfx.bcc_overexpose` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Overexpose** (BCC Lights), implemented only from the public control list in `research/parts/third_continuum.md`. No third-party code, binaries or presets were used.

## Behavior

The public documentation lists only four controls (Amount, Intensity, Blur, GPU Rendering): it reproduces the overexposure that results when a film camera is stopped. This plugin implements the three renderable controls plus the shared Mix with Original control in a single direct pixel shader. Output is premultiplied RGBA8 at source dimensions.

1. **Early-out.** `amount <= 0`, `intensity <= 0` or `mix_with_original <= 0` copies the source exactly.
2. **Exposure gain.** `gain = 1 + (intensity/100) * (0.25 + 1.75 * amount/100)`. At Intensity 100 and Amount 100 the image is exposed 3x; Intensity 400 reaches 9x.
3. **Highlight bloom.** A bounded 9-tap bilinear kernel (center + 4 axial + 4 diagonal taps on a 3x3 grid) samples the source at radius `blur/100 * min(w,h) * 0.075`. Each tap is un-premultiplied, multiplied by the gain, thresholded with `mix(0.82, 0.28, amount)` and accumulated with weights 0.20 center / 0.10 others.
4. **Highlight rolloff.** Exposure and bloom are summed, then highlights desaturate toward luma and lift toward white before a per-channel filmic shoulder `x <= 0.75 ? x : 0.75 + 0.25*(1 - exp(-(x-0.75)/0.25))`. Source alpha is preserved and RGB is re-premultiplied; Mix with Original blends back to the source.

### Clean-room approximations and limitations

- Defaults, ranges and internal formulas are not published by Boris FX. The gain curve, threshold mapping, bloom kernel, highlight desaturation and filmic shoulder are original clean-room approximations; the documented control names (Amount, Intensity, Blur) and their conceptual roles are preserved.
- The documented GPU Rendering selector is a host rendering preference with no visual effect in a CPU WASM plugin and is omitted.
- Blur is a fixed 9-tap disk-like blur, not an arbitrary-radius multi-pass Gaussian. Very small blur values collapse toward local highlight extraction.
- No additional undocumented controls (tint, grain, halation, etc.) are exposed.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `amount` | float | 50 | 0..100 percent | Effect controls | Amount of overexposure: lowers the highlight extraction threshold and drives the bloom and white lift. |
| `intensity` | float | 100 | 0..400 percent | Effect controls | Intensity of the film-stop exposure gain and bloom. 100 is neutral gain scale, 0 disables the effect, up to 400 blows highlights out strongly. |
| `blur` | float | 25 | 0..100 percent | Effect controls | Softness/spread of the highlight bloom sampled by the 9-tap kernel; 0 keeps bloom tight, 100 spreads it across roughly 7.5% of the short side. |
| `mix_with_original` | float | 100 | 0..100 percent | Effect controls | Shared Continuum blend back toward the untouched source (0 = original, 100 = fully overexposed). |

## Inputs and output

- Implicit `source` RGBA8 premultiplied input only; no extra inputs are declared.
- Output `rgba8`, dimensions `same` as source. Alpha is preserved; RGB values are clamped to [0,1] and premultiplied by source alpha.

## Presets

- `mild_halation`: Subtle stopped-down glow that keeps skin tones intact.
- `stopped_up_plus_2`: Two-stop exposure lift with a balanced warm-white highlight rolloff.
- `blown_highlights`: Hard, bright overexposure with a broad bloom and strongly desaturated highlights.
- `soft_dream`: Soft, diffused exposure used as a dreamy beauty look.
- `flash_whiteout`: Aggressive flash frame that drives almost everything to white.
- `half_mix`: Mild overexposure blended halfway back with the original footage.

## Fuel and performance

Single pass, no named passes, buffers or state. Per active pixel: linear setup plus a bounded 9-iteration loop (36 bilinear input taps) and one filmic tone evaluation per channel. The loop cannot run more than 9 times and there is no recursion, texture noise, FBM or spatial multi-pass. Early-outs skip the loop entirely when Amount, Intensity or Mix is zero.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_overexpose' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_overexpose' --out 'D:\fx\ninocut-fx-test\wave12\bcc_overexpose\plugin.wasm' --no-package --json
```

MIT License.
