# BCC Rays

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rays` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Rays** (BCC Lights), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party code, binaries or presets were used.

## Behavior

BCC+ Rays creates realistic volumetric light rays from highlights; rays appear to pass through objects and add three-dimensional light shafts. The documented filter exposes 22 controls in 6 groups. This plugin reproduces every renderable control in a single direct pixel shader; output is premultiplied RGBA8 at source dimensions.

1. **Early-out.** `mix_with_original <= 0` copies the source exactly. Rays are skipped when Brightness or Rays opacity is zero. The Light Source glow is skipped when Light Source Brightness or Brightness is zero.
2. **Radial ray march.** For each pixel the shader marches 12 bounded taps from the pixel back toward normalized `position` using radial scales `q = mix(1, s_min, f^0.85)` with `s_min = max(0.02, 1 - 0.85 * length/100)` and weights `(1-f)^1.6`. Each bilinear source tap is un-premultiplied, thresholded using smoothstep around `threshold/100` (width grows with Blur), and contributes highlight luma times source alpha. Rays From Alpha Off / Alpha Only / Color + Alpha select color highlights, alpha threshold energy, or their sum. Blur also fans each tap around the radial line by up to ±0.75*Blur*(1-q) radians.
3. **Texture and Shimmer.** Texture multiplies rays by two coherent noise fields sampled in polar space (angular ribbons and radial detail) scaled by Texture Size and offset by Texture Phase. Shimmer multiplies by an animated screen-space noise field controlled by Shimmer Amount/Phase. Both are pure functions of position, time and parameters.
4. **Light Source.** A soft super-Gaussian glow (sigma = (1.5% + 14.5% * light_size) of the short side) is added at Position with Light Source Brightness.
5. **Composite.** Rays and glow are tinted by Color times Brightness, modulated by Rays opacity, and added to the source scaled by Source opacity. Rays Under Source 0 overlays rays ignoring source alpha; 100 attenuates rays by (1 - source alpha) so they sit behind opaque regions. Output alpha grows additively with light; RGB is clamped to output alpha. Mix with Original blends back to the untouched source.

### Clean-room approximations and limitations

- Boris FX does not publish defaults, ranges, formulas or presets for these controls. The 12-tap radial gather, threshold mapping, Blur fan, noise texture/shimmer formulas, glow sigma mapping and ranges are original clean-room choices; documented control names, groups and conceptual behavior are preserved.
- `GPU Rendering` is a host rendering preference with no visual effect in a CPU WASM plugin and is omitted.
- Shimmer evolves with the host `time` value in addition to Shimmer Phase; the result is deterministic for a given frame and parameter set.
- Rays are computed in a single pass without multi-frame temporal accumulation or Mocha masking; the shared Mocha/Pixel Chooser host controls are not part of this standalone effect.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `position` | vec2 | [0.5,0.4] |   | Rays Group | Source point from which the rays emanate, in normalized image coordinates (0..1). |
| `length` | float | 100 | 10..200 percent | Rays Group | Ray length: maps the radial march start scale from 0.02 (200%) up to 0.915 (10%). Longer values stretch rays farther from the light source. |
| `brightness` | float | 100 | 0..400 percent | Rays Group | Master brightness multiplying the rays and the light source glow; 0 turns all generated light off. |
| `color` | color | "#ffffff" |   | Rays Group | Tint color of the rays and light source. Its alpha scales the generated light. |
| `blur` | float | 25 | 0..100 percent | Rays Group | Blur/softness applied to rays: fans the 12 radial taps around the source-to-pixel line and widens threshold transitions. 0 gives crisp rays. |
| `threshold` | float | 55 | 0..100 percent | Rays Group | Highlight cutoff used to generate rays. Only pixels brighter than this threshold emit; higher values give fewer, more defined rays. |
| `light_brightness` | float | 80 | 0..400 percent | Light Source Group | Brightness of the soft glowing light source placed at Position. |
| `light_size` | float | 30 | 0..100 percent | Light Source Group | Radius of the soft light source glow as a percentage of the short image side (roughly 1.5% to 16%). |
| `texture_amount` | float | 0 | 0..100 percent | Texture Group | Strength of angular/radial procedural texture modulation across the rays; 0 leaves rays smooth. |
| `texture_size` | float | 25 | 1..100  | Texture Group | Scale/frequency of the ray texture ribbons: larger values create finer angular variation. |
| `texture_phase` | float | 0 | 0..100  | Texture Group | Offsets the procedural ray texture; animate to evolve the pattern deterministically. |
| `shimmer_amount` | float | 0 | 0..100 percent | Shimmer Group | Strength of animated boiling/shimmer modulation multiplying the ray light. |
| `shimmer_phase` | float | 0 | 0..100  | Shimmer Group | Adds a controllable offset to the shimmer noise so the pattern can be keyframed or randomized. |
| `rays_opacity` | float | 80 | 0..100 percent | Opacity Group | Opacity of the generated rays and light source glow; 0 removes all rays. |
| `source_opacity` | float | 100 | 0..100 percent | Opacity Group | Opacity of the underlying source image before compositing rays. |
| `rays_from_alpha` | enum | "Off" |   | Alpha Group | Off: rays come only from color highlights. Alpha Only: rays come from source alpha instead. Color + Alpha: combines thresholded color highlights with alpha-generated rays. |
| `rays_under_source` | float | 0 | 0..100 percent | Alpha Group | 0 composites rays on top of the source disregarding its alpha; 100 places rays behind opaque source regions so they only extend into transparent areas. |
| `mix_with_original` | float | 100 | 0..100 percent | Rays Group | Shared Continuum blend back toward the untouched source (0 = original, 100 = fully filtered). |

## Inputs and output

- Implicit `source` RGBA8 premultiplied input only; no extra inputs are declared.
- Output `rgba8`, dimensions `same` as source. RGB is premultiplied and clamped to output alpha; the source alpha is expanded only where generated light is visible (and is reduced by Rays Under Source over opaque regions).

## Presets

- `soft_god_rays`: Warm volumetric rays through a bright upper-center window.
- `hard_sunbeams`: Tight, high-contrast sunbeams from an off-center hard highlight.
- `alpha_rays_under`: Rays generated from alpha and tucked behind opaque foreground for title cards.
- `shimmering_fan`: Textured magenta-tinted rays with active boiling shimmer.
- `cool_volumetric`: Broad cool-blue rays for night, concert and sci-fi scenes.
- `subtle_fill`: Low-strength accent rays that preserve the source exposure.

## Fuel and performance

Single pass, no named passes, buffers or state. Per active pixel: at most 12 radial iterations, each with 4 bilinear source taps (48 taps total), plus 2-4 bounded noise2 calls when Texture/Shimmer are active. No FBM, recursion or unbounded loops. Work is skipped when Brightness, Rays opacity or Mix is zero; transparent/empty regions still run the ray loop only when rays are enabled.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rays' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rays' --out 'D:\fx\ninocut-fx-test\wave12\bcc_rays\plugin.wasm' --no-package --json
```

MIT License.
