# BCC RGB PixelNoise

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rgb_pixelnoise` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC RGB PixelNoise** (BCC Stylize), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented effect adds noise independently to each RGB colour channel; alternatively it adds noise to the source luminance channel while leaving pixel colours unchanged. The documented controls are Percentage, Luma Noise, Red/Green/Blue Noise, Lock Noise Ratio, Noise, Clipping, Random Seed, Perturbation and Perturbation Seed.

### Clean-room model

1. **Premultiplied I/O**: The source RGBA8 pixel is un-premultiplied to straight RGB. Noise is added, clipped or wrapped, and the result is re-premultiplied by the unchanged source alpha. Transparent pixels (`a = 0`) are untouched.
2. **Percentage gate**: A deterministic hash `gate = hash3(x, y, seed)` in `[0,1)` decides which pixels are affected. Noise is applied only when `gate < percentage/100`; at the 100% default every pixel passes. Pixels outside the gate keep their exact source value.
3. **Random seed / perturbation**: The effective hash seed is `random_seed * 0.137 + (perturbation/100) * (frame * 1.937 + time * 2.713 + perturbation_seed * 0.3829)`. At Perturbation 0 the pattern is static and Perturbation Seed has no visual effect; increasing Perturbation mixes in frame/time drift plus Perturbation Seed so the pattern changes from frame to frame. This seed-mixing scheme is a clean-room approximation of the documented Random Seed / Perturbation / Perturbation Seed behaviour.
4. **Luma Noise on**: Four hashes are computed per affected pixel (gate plus three lanes). The lane-1 signed value `n = hash*2 - 1` is scaled by `Noise/100` and added identically to R, G and B: `delta = n * noise/100`. This shifts luminance but preserves R-G and G-B differences, so hue/chroma relationships stay unchanged.
5. **Luma Noise off, Lock Noise Ratio off**: Each channel gets its own independent signed hash `n_c = hash(lane_c)*2 - 1`; `R += n_R * red_noise/100`, and likewise for G and B.
6. **Luma Noise off, Lock Noise Ratio on**: One shared signed hash (lane 1) drives all three channels: `R += n * red_noise/100`, `G += n * green_noise/100`, `B += n * blue_noise/100`. With equal channel amounts every channel gets the same delta (luminance noise). With unequal amounts the linked channel ratios add a consistent colour bias instead of independent per-channel jitter, reducing the variety of noisy colours — matching the documented description of Lock Noise Ratio.
7. **Clipping**: On (default) clamps each channel to `[0,1]`. Off wraps with `v - floor(v)`, implementing modulo-256 overflow in normalized space (1.004 wraps to 0.004, -0.004 wraps to 0.996).
8. **Alpha**: Source alpha is preserved exactly and output RGB remains premultiplied.

Amplitudes, hash mixing, the percentage gate and the frame/time perturbation formula are clean-room approximations; the vendor documents controls but not its random generator or scaling constants. Shared Continuum controls (GPU Rendering, PixelChooser/Mocha, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| percentage | float | 100 | 0..100 % | Percentage of pixels receiving noise. |
| luma_noise | bool | false | - | Add one common signed delta to R, G and B; keeps colour differences. |
| red_noise | float | 20 | 0..100 % | Red-channel amplitude when Luma Noise is off. |
| green_noise | float | 20 | 0..100 % | Green-channel amplitude when Luma Noise is off. |
| blue_noise | float | 20 | 0..100 % | Blue-channel amplitude when Luma Noise is off. |
| noise | float | 20 | 0..100 % | Luminance amplitude when Luma Noise is on. |
| lock_noise_ratio | bool | false | - | Off: independent RGB hashes. On: one shared signed hash scaled by per-channel amounts. |
| clipping | bool | true | - | On: clamp 0..1. Off: wrap modulo 1. |
| random_seed | int | 1 | 0..100000 | Selects the noise pattern. |
| perturbation | float | 0 | 0..100 % | Temporal seed drift (frame/time); 0 = static. |
| perturbation_seed | int | 0 | 0..100000 | Extra seed for the perturbation sequence. |

### Inputs

None. The effect uses only the implicit `source` input.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| clean_rgb | Default independent RGB noise. | 100%, 20/20/20, clipping, seed 1 |
| luma_noise | Pure luminance noise. | luma_noise true, noise 30 |
| locked_luma | Shared-hash noise with equal amounts. | lock true, 25/25/25 |
| subtle_grain | Fine light RGB grain. | 8/8/8, seed 7 |
| heavy_static | Strong per-frame changing static. | 55/50/60, perturbation 25, seed 23 |
| digital_wrap | Wrap overflow instead of clamping. | clipping false, 45/40/50, 80% |
| sparse_salt | Sparse strong RGB speckle. | percentage 12, 80/80/80, seed 41 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Default path: one direct per-pixel shader, zero texture taps, zero loops and zero passes. Inactive paths early-out without hashing: Percentage 0, all active amounts 0, alpha 0, or a pixel outside the percentage gate. Each affected pixel evaluates 4 deterministic `hash3` calls (gate + 3 lanes; lane 3 is unused in luma mode). Build validation with SDK 1.8.0 `Build.exe --check` and build passes; rendering validation is performed by the suite harness.
