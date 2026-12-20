# BCC+ Atmospheric Glow Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_atmospheric_glow_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Atmospheric Glow Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both render passes guard the active range and the final shader early-outs, bypassing all atmospheric groups.
2. **Progress, hump and dissolve.** `t = completion/100`; `u` blends toward `t^2` (Ease In), `1-(1-u)^2` (Ease Out) and smoothstep (Ease Mid). The envelope `env = (4u(1-u))^(1 + Ease Mid)` is 0 at the ends and peaks mid-transition; it drives glow, rays, smoke/fog, orbs, vignette and grain. The underlying dissolve is `d = clamp(0.5 + (t-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Pass `ag_mix` (rgba32f).** Duration-timed premultiplied mix of source and `to`.
4. **Pass `ag_glow` (rgba32f).** Thresholded glow source of `ag_mix`: mask = smoothstep(threshold, threshold+0.25, luma) for Glow from Alpha = Color, smoothstep on alpha for Alpha, or the max of both for Color + Alpha. Stores `premult RGB * mask` and mask in alpha.
5. **Glow (5-tap cross).** For each RGB channel, samples `ag_glow` at center (weight 0.36) and four axial taps at radius `radius * channel_scale` (weight 0.16 each), multiplies by glow_color and `Intensity/100 * env`. Glow Under Source adds glow behind the base weighted by `1 - base_alpha`; otherwise Blend Mode composites over the base (Screen default: `b + g*(1-b)`; Add; Lighten = max; Overlay) and the emitted glow luminance raises alpha.
6. **Volumetric Rays.** When enabled, 4 bounded nearest taps of `ag_glow` are averaged along the line from each pixel toward the ray source. Source = `ray_source` normalized position, drifting horizontally by `ray_drift% * (u - 0.5)` of frame width. Ray brightness = average * rays_color * Rays Brightness/100 * Rays Length/100 * env * smoothstep(rays_threshold, rays_threshold+0.25, average luma). Blended with Screen or Add, before (Pre Glow) or after (Post Glow) the glow.
7. **Smoke / Fog.** Procedural, texture-free FBM noise (direct seeded `fbm2`): 3-octave smoke at `smoke_scale*3` and 2-octave fog at `fog_scale*2`, coordinates normalized by the shorter frame side and drifted by `noise_speed * t`; shaped by `clamp((n-0.42)*2.2)` / `clamp((n-0.35)*1.8)`, tinted by smoke_color/fog_color, scaled by opacities and env, screen-composited. Configuration selects Pre Glow, Post Glow, or Smoky Rays (post-composited and additionally textures the ray layer by `0.35 + 0.65*smoke`).
8. **Prism.** Radial per-channel sampling of `ag_mix`: red at 1.0x, green at 0.6x, blue at 0.3x of a radial offset `Prism Amount/100 * 3% * min(w,h) * env * (0.35+0.65*weight) * mix(banded radius, continuous radius, weight)` (5 radial bands). Shifted channels are tinted toward prism_long (red), prism_mid (green) and prism_short (blue) colors and mixed 80% into the result.
9. **Grain.** Deterministic `hash2` on pixel coordinates quantized by Grain Size, seeded by grain_seed, re-seeded per frame with `floor(frame)` when Animate is on; monochrome or per-channel; amplitude `Grain Amount/100 * env * 0.35`.
10. **Orbs.** Bounded loop of `orbs_count` (1..8) procedural lens discs placed by seeded hash in the central 12..88% of the frame, gently drifting with `time * orbs_speed`; radius 4..10% of the shorter side times orbs_scale; falloff `(1-dist/r)^mix(5, 1.3, Falloff)`; tinted orbs_color, weighted by orbs_intensity and env; blended by Screen or Add.
11. **Vignette.** Radial metric mixing a rectangular (`max(|x|,|y|)`) and circular (`hypot(x,y)/sqrt2`) metric by Roundness, thresholded around `Size*0.9` with softness `0.03 + Softness/100*0.5`, blended toward vignette_color at current alpha by Vignette Opacity * env.
12. **Post Color Correct.** When enabled: unpremultiply, channel gains, Temperature (+/-20% red/blue), Cyan/Magenta (+/-10%), Rec.709 saturation, hue rotation, brightness offset, contrast around 0.5, gamma; clamp and re-premultiply. Final output clamps RGB to alpha.
13. **View.** Output (normal), Glow (glow layer on opaque black), Threshold (grayscale glow threshold matte), active only during `0 < completion < 100`.

### Clean-room approximations and limits

- The official filter lists 134 controls in 12 groups; this plugin is a deliberately simplified clean-room model using 73 typed parameters. Defaults, ranges, formulas, noise coordinates and numeric constants are MainFX choices. Omitted or merged controls: RGB-independent glow only scales radius (not separate point curves); Glow from Alpha is a single 3-option enum (no separate mode list); Edge Mode for glows (Transparent/Repeat/Reflect/Wrap) is replaced by clamped nearest pass taps; Volumetric Rays Source Start/End/Ease are reduced to one Source point plus linear Drift; rays are sampled from the glow thresholded source, so `rays_threshold` gate applies to the averaged ray field; smoke sprites, sprite softness, coherence, density tuning, fog level, use source alpha, fog blend mode and smoky-ray tuning are omitted; prism uses three radial channel shifts plus colored tint rather than wavelength-weighted prism bands; grain omits per-channel amounts, softness, response position/range/minimum; orbs omit invert illumination, depth blur, intensity/scale/color randomness, light source, coherence and complex flicker (only gentle drift); vignette omits color blur, blur X/Y, aspect ratio and X/Y softness; post color correct is behind a single Enable toggle; HUD-only controls (OSC Enable, View Ease Curve, GPU Rendering) and shared host controls are omitted.
- Smoke/fog noise is evaluated only when atmosphere is enabled; rays only when rays are enabled; orbs loop only when orbs are enabled — disabling groups keeps the per-pixel cost low.
- **Taps / fuel:** 2 full-frame passes (`ag_mix`, `ag_glow`, 4 reads each) + shader. Default (glow only) reads `ag_mix` 4 times and `ag_glow` 15 times (5 taps x 3 channels). Enabling rays adds 12 pass reads; prism adds 3; smoke/fog adds 2 FBM evaluations (5 octave noise calls total); orbs add up to 8 loop iterations; grain adds up to 3 hash calls. All work is bounded and constant per pixel (no unbounded blur loops), so the heaviest combined preset stays within the host per-pixel fuel budget (200M + 1024 per pixel, capped at 2B); on very large frames with every optional group enabled, prefer fewer simultaneous groups or lower orbs_count if fuel exhaustion is reported.

## Parameters (73)

**Main:** `completion` 0..100 (0; exact 0/1 early-out).

**Glow Group:** `view` Output | Glow | Threshold (Output); `intensity` 0..400% (100); `glow_color` #ffffff; `radius` 1..300 px (48); `threshold` 0..100% (55); `glow_from_alpha` Color | Alpha | Color + Alpha (Color); `glow_under_source` (false); `glow_blend` Screen | Add | Lighten | Overlay (Screen); `red_scale`, `green_scale`, `blue_scale` 0.25..4 (1).

**Volumetric Rays Group:** `rays_enable` (false); `rays_pre_post` Pre Glow | Post Glow (Post Glow); `rays_blend` Screen | Add (Screen); `rays_length` 0..100% (40); `rays_brightness` 0..400% (100); `rays_color` #fff1d0; `rays_threshold` 0..100% (60); `ray_source` vec2 [0.5, 0.35]; `ray_drift` -100..100% (0).

**Smoke/Fog Group:** `atmosphere_enable` (false); `atmosphere_config` Pre Glow | Post Glow | Smoky Rays (Post Glow); `smoke_opacity` 0..100% (35); `smoke_color` #8a94a6; `smoke_scale` 0.25..8 (1.5); `fog_opacity` 0..100% (25); `fog_color` #dfe8f5; `fog_scale` 0.25..8 (0.8); `noise_speed` 0..10 (1); `noise_seed` int 0..9999 (1).

**Prism Group:** `prism_enable` (false); `prism_amount` 0..100% (20); `prism_weight` 0..100% (60); `prism_short_color` #3366ff; `prism_mid_color` #33cc66; `prism_long_color` #ff4433.

**Grain Group:** `grain_enable` (false); `grain_monochrome` (true); `grain_size` 1..10 px (2); `grain_amount` 0..100% (12); `grain_animate` (true); `grain_seed` int 0..9999 (7).

**The Orbs Group:** `orbs_enable` (false); `orbs_count` int 1..8 (5); `orbs_intensity` 0..100% (40); `orbs_scale` 0.1..4 (1); `orbs_falloff` 0..100% (60); `orbs_color` #ffe6b0; `orbs_speed` 0..10 (1); `orbs_seed` int 0..9999 (3); `orbs_blend` Screen | Add (Screen).

**Vignette Group:** `vignette_enable` (false); `vignette_color` #000000; `vignette_opacity` 0..100% (50); `vignette_size` 0..100% (55); `vignette_softness` 0..100% (40); `vignette_roundness` 0..100% (100).

**Post Color Correct Group:** `cc_enable` (false); `hue` -180..180 (0); `saturation` 0..400 (100); `brightness` -100..100 (0); `contrast` 0..400 (100); `gamma` 0.1..4 (1); `temperature` -100..100 (0); `cyan_magenta` -100..100 (0); `red`, `green`, `blue` 0..400 (100).

**Animation Tuning group:** `ease_in`, `ease_mid`, `ease_out` 0..100 (0); `dissolve_duration` 0..100 (100).

Units, labels, groups and full descriptions for every parameter are in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip that dissolves in under the atmospheric treatment. |

## Presets

`classic_glow`, `golden_rays`, `smoky_fog`, `lens_orbs_night`, `prismatic_grain`, `warm_vignette`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_atmospheric_glow_dissolve --check --json
Build.exe --dir plugins/bcc_atmospheric_glow_dissolve --out dist/bcc_atmospheric_glow_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_atmospheric_glow_dissolve --effect-preset golden_rays --effect-params '{"completion":45}' --effect-input to=shot2.png`. MIT license.
