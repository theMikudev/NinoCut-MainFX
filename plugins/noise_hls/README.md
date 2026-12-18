# Noise HLS

NinoCut MainFX effect `com.themikudev.mainfx.noise_hls` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-noise-hls`).

Noise HLS adds noise independently to hue, lightness and saturation. Unlike Noise HLS Auto it does not animate on its own: animation comes from keyframes on Noise Phase.

## Formula (explicit NinoCut definition)

Adobe documents only that noise is added to the HLS components with weights, that Grain gives film-like grain controlled by Grain Size, and that Noise Phase drives animation. NinoCut uses this deterministic model:

- **HSL conversion**: straight RGB -> HSL exactly like Color Balance (HLS): `L = 0.5 * (max + min)`, `S = (max - min) / (1 - |2L - 1|)`, `H` in [0,1) from the standard 6-sector formula (0 at achromatic pixels). After noise, HSL -> RGB uses the standard `C = (1 - |2L - 1|) * S` sector reconstruction and adds `L - C/2`.
- **Per-channel noise** (independent seeds 1 = hue, 2 = lightness, 3 = saturation, at pixel `(x, y)`):
  - **Uniform**: `n = hash3(x * 0.731 + seed * 3.17 + 5, y * 0.613 + seed * 1.73 + 11, noise_phase + seed * 0.5)`.
  - **Squared**: same hash, then high-contrast mapping `v = sign(v0) * sqrt(|v0|)` on the centered value `v0 = 2n - 1`.
  - **Grain**: `n = 0.65 * noise3(x/gs + s1, y/gs + s2, phase * 0.5 + s3, 3) + 0.35 * noise3(2x/gs + 17.3 + s1, 2y/gs + 9.1 + s2, phase * 0.5 + s3, 7)`, where `gs = max(grain_size, 0.25)` is the grain cell size in pixels and `s1/s2/s3` are seed-derived offsets. This yields smooth, spatially correlated film-like grain with a finer sub-octave.
  - Signed noise `v = 2n - 1` in [-1,1].
- **Applied weights**: `H' = mod(H + v_h * (hue/100) * 0.5, 1)`, `L' = clamp(L + v_l * (lightness/100) * 0.5, 0, 1)`, `S' = clamp(S + v_s * (saturation/100) * 0.5, 0, 1)`. At 100 each amount shifts by up to +/-0.5 of the channel range (hue: +/-180 degrees). Because hue does not affect achromatic pixels, hue-only noise leaves gray pixels unchanged unless saturation noise is also present.
- **Noise Phase**: the only animation driver. Integer/any steps in Noise Phase select new Uniform/Squared patterns; Grain morphs smoothly as phase advances (0.5 noise-cell per revolution so -100..100 covers a wide range). Keyframe `noise_phase` with linear/ease interpolation to animate grain over time.
- **Alpha**: straight RGB is converted and clamped 0..1, then premultiplied by the unchanged source alpha.
- **Limits**: Hue/Lightness/Saturation 0..100%, Grain Size 0.5..64 px (used only by Grain; shader clamps >= 0.25), Noise Phase -100..100 revolutions. Cost: 3 hashes (Uniform/Squared) or 6 noise3 calls (Grain) per pixel.

NinoCut defaults are choices (Adobe does not document numeric defaults): Noise Uniform, Hue 0, Lightness 10, Saturation 0, Grain Size 2 px, Noise Phase 0.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise | enum | "Uniform" | Uniform, Squared, Grain | Noise type: Uniform (even noise), Squared (high-contrast noise pushed toward extremes) or Grain (smooth film-like grain scaled by Grain Size). |
| hue | float | 0 | 0..100 (percent) | Noise amount added to hue. At 100 the per-pixel shift spans up to +/-0.5 hue turns (+/-180 degrees). |
| lightness | float | 10 | 0..100 (percent) | Noise amount added to lightness. At 100 the shift spans up to +/-0.5 of the 0..1 lightness range. |
| saturation | float | 0 | 0..100 (percent) | Noise amount added to saturation. At 100 the shift spans up to +/-0.5 of the 0..1 saturation range. |
| grain_size | float | 2 | 0.5..64 (pixels) | Grain cell size in pixels for the Grain noise type; larger values create coarser film grain. Ignored by Uniform and Squared. |
| noise_phase | float | 0 | -100..100 (revolutions) | Random-generator phase for noise. Noise HLS does not auto-animate; keyframe Noise Phase to animate (integer steps change Uniform/Squared noise, Grain morphs smoothly). |

## Presets

| Preset | Description |
| --- | --- |
| `uniform_lightness` | Even lightness grain (Uniform, Lightness 25). |
| `squared_contrast` | High-contrast noise across hue, lightness and saturation. |
| `film_grain` | Fine film-like grain with mild lightness and saturation noise. |
| `coarse_grain` | Large 8 px grain cells with hue, lightness and saturation noise. |
| `hue_chroma` | Mostly hue and saturation chroma noise. |
| `phase_shifted` | Grain sampled at a non-zero Noise Phase (12.3 revolutions). |

## Notes and limitations

- Output is RGBA8, dimensions same as source; alpha is preserved.
- Noise HLS has no Cycle Noise / auto animation controls (matching Adobe's distinction from Noise HLS Auto); keyframe `noise_phase` for animated grain.
- Grain Size affects only the Grain type; Uniform and Squared are per-pixel white noise.
- Hue noise wraps modulo 1; lightness and saturation clamp to 0..1, so large amounts clip at black/white and fully saturated/desaturated limits.

## Build

`Build.exe --dir plugins\noise_hls --check --json` then `Build.exe --dir plugins\noise_hls --json`. License MIT. Original NinoCut DSL v3 implementation.
