# Noise HLS Auto

NinoCut MainFX effect `com.themikudev.mainfx.noise_hls_auto` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-noise-hls-auto`). Primary source: Adobe "Noise & Grain effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/noise-grain-effects.html).

Noise HLS Auto adds noise independently to hue, lightness and saturation and animates the noise automatically. Its controls match Noise HLS except that **Noise Phase** is replaced by **Noise Animation Speed**: there is no phase keyframe to manage; the noise phase advances with elapsed time scaled by the speed.

## Inputs

_No extra inputs._ Implicit input 0 (= source) is RGBA8 premultiplied.

## Formula (explicit NinoCut definition)

Adobe documents only that noise is added to the HLS components, that Noise chooses Uniform/Squared/Grain-like noise, that Grain Size is active for Grain, and that Noise Animation Speed controls the automatic animation rate (and can be animated). NinoCut uses the same deterministic model as `noise_hls` with an automatic phase:

- **Automatic phase**: `phase = time * noise_animation_speed`, where `time` is elapsed time in seconds (frame / fps) supplied by the host and speed is in **noise revolutions per second**. At frame 0, `time = 0` so `phase = 0` for any speed. Speed 0 freezes the noise at phase 0; positive speed animates forward; negative speed runs backward. Example: at 30 fps and speed 1, phase advances by 1/30 revolution per frame.
- **HSL conversion**: straight RGB -> HSL: `L = 0.5*(max+min)`, `S = (max-min) / max(1 - |2L-1|, 0.00001)` (0 for achromatic pixels), `H` in `[0,1)` from the standard 6-sector formula (0 for achromatic pixels). After noise, HSL -> RGB uses `C = (1 - |2L-1|) * S`, `H' = H * 6` and the standard sector reconstruction plus `L - C/2`.
- **Per-channel noise** (independent seeds 1 = hue, 2 = lightness, 3 = saturation, at pixel `(x,y)`, phase `p`):
  - **Uniform**: `n = hash3(x*0.731 + seed*3.17 + 5, y*0.613 + seed*1.73 + 11, p + seed*0.5)`.
  - **Squared**: same hash, then high-contrast mapping `v = sign(v0) * sqrt(|v0|)` on the centered value `v0 = 2n - 1`.
  - **Grain**: `n = 0.65 * noise3(x/gs + s1, y/gs + s2, p*0.5 + s3, 3) + 0.35 * noise3(2x/gs + 17.3 + s1, 2y/gs + 9.1 + s2, p*0.5 + s3, 7)`, where `gs = max(grain_size, 0.25)` and `s1/s2/s3` are seed-derived offsets. Grain is smooth, spatially correlated film-like noise with a finer sub-octave.
  - Signed noise `v = 2n - 1` in [-1,1] (after Squared shaping when selected).
- **Applied weights**: `H' = mod(H + v_h * (hue/100) * 0.5, 1)`, `L' = clamp(L + v_l * (lightness/100) * 0.5, 0, 1)`, `S' = clamp(S + v_s * (saturation/100) * 0.5, 0, 1)`. At 100 each amount shifts by up to +/-0.5 of that channel's range (hue: +/-180 degrees). Hue noise does not change achromatic pixels unless saturation noise is also present.
- **Alpha**: straight RGB is converted and clamped 0..1, noisy HSL is converted back to straight RGB, then premultiplied by the unchanged source alpha.
- **Animation behavior**: Uniform and Squared use phase directly inside `hash3`, so each frame's fractional phase change selects a completely new per-pixel pattern (noise appears every frame while speed is nonzero). Grain uses phase inside smooth `noise3`, so grain morphs continuously as phase advances; higher speed moves it faster.
- **Animated speed limit**: DSL v3 effects are stateless per frame; the phase is `time * speed(t)`, not a numerical integral of speed over time. Keeping speed constant gives smooth automatic animation. Animating speed changes the rate as documented, but a speed change while `time > 0` also rescales the phase (a jump); use small speed changes or keyframe speed before motion is visible if continuity matters.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise | enum | "Uniform" | Uniform, Squared, Grain | Noise type: Uniform (even hash noise), Squared (high-contrast noise pushed toward extremes) or Grain (smooth film-like grain scaled by Grain Size). |
| hue | float | 0 | 0..100 (%) | Noise amount added to hue. At 100 the per-pixel shift spans up to +/-0.5 hue turns (+/-180 degrees). |
| lightness | float | 10 | 0..100 (%) | Noise amount added to lightness. At 100 the shift spans up to +/-0.5 of the 0..1 lightness range. |
| saturation | float | 0 | 0..100 (%) | Noise amount added to saturation. At 100 the shift spans up to +/-0.5 of the 0..1 saturation range. |
| grain_size | float | 2 | 0.5..64 (px) | Grain cell size in pixels for the Grain noise type; larger values create coarser film grain. Ignored by Uniform and Squared. |
| noise_animation_speed | float | 1 | -60..60 (rev/s) | Automatic animation rate in noise revolutions per second. The noise phase is elapsed time (frame / fps) multiplied by this value: 0 freezes the noise at phase 0, positive values animate forward, negative values run backward. Animate this parameter to accelerate or decelerate the automatic animation. |

## Defaults and limits

- Adobe does not document numeric defaults, ranges or the speed unit for Noise HLS Auto. NinoCut defaults (explicit choices, matching Noise HLS): **Noise = Uniform**, **Hue = 0%**, **Lightness = 10%**, **Saturation = 0%**, **Grain Size = 2 px**, **Noise Animation Speed = 1 rev/s** (automatic animation is active by default).
- Ranges: Hue/Lightness/Saturation 0..100%, Grain Size 0.5..64 px (used only by Grain; shader clamps to >= 0.25), Noise Animation Speed -60..60 rev/s. All amount/phase controls are animatable; Noise is an enum.
- Output is RGBA8, dimensions same as source; alpha is preserved.
- Cost per pixel: 3 `hash3` calls for Uniform/Squared or 6 `noise3` calls for Grain; single pass, no buffers. Fuel budget 200M per frame.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `uniform_lightness` | Even lightness noise (Uniform, Lightness 25, speed 1 rev/s). | `{"noise":"Uniform","hue":0,"lightness":25,"saturation":0,"grain_size":2,"noise_animation_speed":1}` |
| `squared_contrast` | High-contrast noise across hue, lightness and saturation (speed 1). | `{"noise":"Squared","hue":20,"lightness":35,"saturation":25,"grain_size":2,"noise_animation_speed":1}` |
| `film_grain` | Fine film-like grain with mild lightness and saturation noise (Grain, grain size 2, speed 1). | `{"noise":"Grain","hue":0,"lightness":15,"saturation":8,"grain_size":2,"noise_animation_speed":1}` |
| `coarse_grain` | Large 8 px grain cells with hue, lightness and saturation noise (speed 2). | `{"noise":"Grain","hue":5,"lightness":25,"saturation":10,"grain_size":8,"noise_animation_speed":2}` |
| `fast_tv_static` | Fast full-intensity hash static (Uniform, Lightness 30, Saturation 20, speed 24 rev/s). | `{"noise":"Uniform","hue":0,"lightness":30,"saturation":20,"grain_size":2,"noise_animation_speed":24}` |
| `slow_drift_grain` | Slowly drifting soft grain (Grain, grain size 4, speed 0.25 rev/s). | `{"noise":"Grain","hue":0,"lightness":20,"saturation":10,"grain_size":4,"noise_animation_speed":0.25}` |
| `reverse_grain` | Grain animated backward in time (speed -2 rev/s). | `{"noise":"Grain","hue":0,"lightness":20,"saturation":10,"grain_size":3,"noise_animation_speed":-2}` |
| `frozen_grain` | Automatic animation disabled at speed 0 (static grain phase 0). | `{"noise":"Grain","hue":0,"lightness":20,"saturation":10,"grain_size":2,"noise_animation_speed":0}` |

## CLI examples

```pwsh
# Animated 30-frame grain render (speed drives phase = time * speed)
ninocut render start project.json --output grain.mp4 --frames 0:29 `
  --effect-plugin com.themikudev.mainfx.noise_hls_auto --effect-preset film_grain `
  --session-id <ID> --json

# Static frame with keyframed speed ramp
ninocut render start project.json --output ramp.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.noise_hls_auto --effect-preset uniform_lightness `
  --effect-params '{"noise_animation_speed":{"keyframes":[{"frame":0,"value":0.0},{"frame":60,"value":4.0}],"interpolation":"ease"}}' `
  --session-id <ID> --json
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/noise_hls_auto' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/noise_hls_auto' --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
