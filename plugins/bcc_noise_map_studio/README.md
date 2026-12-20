# BCC+ Noise Map Studio

NinoCut MainFX effect `com.themikudev.mainfx.bcc_noise_map_studio` — clean-room v3 implementation of **BCC+ Noise Map Studio** (Boris FX Continuum 2027, category *BCC Textures*).

A deterministic 3D procedural noise generator for rich, evolving textures. Monochrome noise can act as a dynamic background, organic matte or control source; gradient colorizing and blend modes turn it into finished stylized textures. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Group | Documented control(s) | Implementation |
| --- | --- | --- |
| Noise | Type: Cloudy, Bubbly, Eroded Terrain, Sharp Ridges | `type` enum selecting the 3D fbm shaping formula. |
| Noise | Texture Style: Smooth, Blocky, Organic Cells, Cracks | `texture_style` enum; Smooth none, Blocky value quantization, Organic Cells Worley F1 blend, Cracks dark contour fissures from a second fractal field. |
| Noise | Terrain Offset, Pattern Size, Octaves, Frequency Step, Detail Strength, Seed | `terrain_offset` (±0.45 threshold shift), `pattern_size` (1..100 → 0.605..11.0 units), `octaves` (int 1..8), `frequency_step` (1..3), `detail_strength` (octave gain 0.2..0.85), `seed` (int 0..99999, reduced mod 97). |
| Shape | Swirl, Swirl Depth | `swirl` ±360° twist around frame center with exponential radial falloff; `swirl_depth` 0..100% controls strength/falloff. |
| Shape | Terrace Steps, Terrace Smoothness | `terrace_steps` int 0..24 (0 = off); `terrace_smoothness` 0..100% sets step-edge softness. |
| Adjust | Input Black/White, Field, Invert, Bias, Gain, Gamma, Output Black/White | `input_black`, `input_white`, `field`, `invert`, `bias`, `gain`, `gamma`, `output_black`, `output_white` applied in that order after Shape and Sharpen. |
| Sharpen | Enable, Sharpen Amount, Sharpen Radius | `sharpen_enabled` bool, `sharpen_amount` 0..500%, `sharpen_radius` 0..20 px; 5-tap cross unsharp mask between noise generation and Adjust. |
| Color | Edit Gradient, Gradient Hue, Saturation, Lightness | `gradient` typed color ramp (2..8 stops); `gradient_hue` ±180° YIQ chroma rotation; `gradient_saturation` 0..200%; `gradient_lightness` -100..100% blend toward black/white. |
| Animation | Mode (Loop Auto / Manual Keyframe), Morph Amount, Loop Duration, Auto Drift X/Y, Evolution, Offset X/Y (tiles) | `animation_mode`; `morph_amount`; `loop_duration` seconds; `auto_drift_x`/`auto_drift_y` tiles/s (Auto mode); `evolution` (Manual mode); `offset_x_tiles`/`offset_y_tiles` always added. |
| Blend | Mode, Mix with Original, GPU Rendering | `mode` (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference); `mix_with_original` 0..100%; `gpu_rendering` compatibility enum (no output effect). |

Boris FX does not publish numeric defaults, ranges, presets or internal formulas; defaults, bounds, presets and formulas here are clean-room choices. Mocha/Pixel Chooser masking, Compare Mode, FX Editor graph UI and host colour management are omitted. "Edit Gradient" is mapped to a typed v3 gradient parameter.

## Formulas (clean-room)

1. **Coordinates and Swirl** (pass `nms_noise_pass`). `nx = ((x+0.5)/W - 0.5) * (W/H)`, `ny = (y+0.5)/H - 0.5`. If |Swirl| > 0, `depth = swirl_depth/100`, `r² = nx² + ny²`, rotation angle `θ = radians(swirl) * (0.25 + 0.75*depth) * exp(-r² * (1.5 + 1.5*depth))`; rotate (nx, ny) by θ to get (sx, sy).
2. **Animation.** `m = morph_amount/100`.
   - *Loop (Auto)*: `phase = fract(time / loop_duration)`, `R = 0.5 + 2.5*m`, circular offset `(cos(2π·phase)·R, sin(2π·phase)·R)`; drift `(auto_drift_x, auto_drift_y) · time`; `z = 2.7`.
   - *Manual (Keyframe)*: circular offset and auto drift are zero; `z = evolution * (0.25 + 1.75*m) + 2.7`. Animate `evolution` and `offset_x_tiles`/`offset_y_tiles` (or the drift params in Auto).
   - Pattern coordinates: `px = (sx + circ_x + offset_x_tiles + drift_x) * S + 11.3`, `py = (sy + circ_y + offset_y_tiles + drift_y) * S + 5.7`, where `S = 0.5 + 10.5 * pattern_size/100`. Seed term `s = mod(seed, 97) * 0.73`; `z0 = z + 2.2*s + 0.37`.
3. **Custom 3D fbm** `F(x,y,z,seed)` with `N = clamp(round(octaves),1,8)`, `fs = frequency_step`, `g = 0.2 + 0.65 * detail_strength/100`:
   `F = clamp(Σ_{k=0}^{N-1} g^k · noise3(fs^k·x, fs^k·y, fs^k·z, seed + 17k) / Σ_{k=0}^{N-1} g^k, 0, 1)`. Only terms up to N are evaluated (short-circuiting branches). `noise3` is the built-in deterministic 3D value noise.
4. **Noise Type** (using `s` in seeds):
   - Cloudy: `F(px+1.3, py+2.1, z0, 3+s)`.
   - Bubbly: `clamp((1.8 * |2F(px+4.7, py+1.9, z0, 13+s) - 1|)^0.85, 0, 1)`.
   - Eroded Terrain: `W = F(0.6px+7.1, 0.6py+3.3, z0+0.3, 31+s, min(N,3))`; `E = F(px+0.9(W-0.5)+1.1, py+0.9(W-0.5)+5.3, z0+1.7, 5+s, N)`; `clamp(0.55E + 0.55(1-|2E-1|) - 0.12, 0, 1)`.
   - Sharp Ridges: `clamp((1 - |2F(px+9.1, py+4.3, z0+0.9, 43+s) - 1|)^1.8 * 1.25, 0, 1)`.
   
   Then `v = clamp(v + 0.45 * terrain_offset/100, 0, 1)`.
5. **Texture Style.**
   - Blocky: `v = floor(v*6 + 0.5)/6`.
   - Organic Cells: `cw = worley2(1.3px + 3.1 + 2.5 sin(z0), 1.3py + 7.7 + 2.5 cos(z0), 59+s)`; `cell = 1 - smoothstep(0, 0.62, cw)`; `v = clamp(mix(v, cell, 0.62) + 0.15(cell - 0.5), 0, 1)`.
   - Cracks: `C = F(1.25px+11.5, 1.25py+3.7, z0+0.6, 71+s, min(N,3))`; `line = 1 - smoothstep(0, 0.10, |2C-1|)`; `v = clamp(v*(1 - 0.82·line) + 0.05·line, 0, 1)`.
6. **Sharpen** (pass `nms_sharp_pass`). When enabled with amount > 0 and radius > 0.05 px, sample the noise pass at `(x,y)` and `(x±r,y)`, `(x,y±r)` (bilinear for neighbors):
   `v = clamp(v0 + 0.35 * (sharpen_amount/100) * (v0 - avg4), 0, 1)`; otherwise copy `v0`. This is a 5-tap cross unsharp mask.
7. **Terrace & Adjust** (final shader). Sample sharpened noise `v0`.
   - Terrace (if steps >= 1): `scaled = v0*steps`, `base = floor(scaled)`, `f = scaled - base`, `sm = terrace_smoothness/100`; step transition is `f >= 0.5` when `sm <= 0.0001`, else `smoothstep(0.5 - 0.5sm, 0.5 + 0.5sm, f)`; `v = (base + transition)/steps`.
   - Field: `v = clamp(0.5 + (v - 0.5) * field/100, 0, 1)`.
   - Input levels: `v = clamp((v - input_black) / max(input_white - input_black, 0.001), 0, 1)`.
   - Invert: `v = 1 - v` if on.
   - Bias: `v = clamp(v + (bias/100) * 0.5 * sin(πv), 0, 1)`.
   - Gain: `v = clamp(0.5 + (v - 0.5) * (1 + gain/100), 0, 1)`.
   - Gamma: `v = clamp(v^(1/gamma), 0, 1)` (gamma clamped 0.1..4).
   - Output levels: `v = clamp(output_black + v * (output_white - output_black), 0, 1)`.
8. **Gradient color and HSL-style controls.** Look up straight RGB from the `gradient` ramp at position `v`. Convert to YIQ (`Y = 0.299R+0.587G+0.114B`, `I = 0.596R-0.274G-0.322B`, `Q = 0.211R-0.523G+0.312B`), scale I/Q by `gradient_saturation/100`, rotate by `gradient_hue` degrees, convert back (`R = Y+0.956I'+0.621Q'`, `G = Y-0.272I'-0.647Q'`, `B = Y-1.106I'+1.703Q'`). For `L = gradient_lightness/100`: if L >= 0, `C = C + (1-C)L`; else `C = C(1+L)`; clamp 0..1.
9. **Blend.** Straight source RGB `S`. `B(mode, S, C)` uses the same per-channel apply formulas as the suite (Normal → C; Add → S+C; Screen → 1-(1-S)(1-C); Multiply → S·C; Overlay → S<0.5 ? 2SC : 1-2(1-S)(1-C); Darken → min; Lighten → max; Soft Light → Pegtop; Hard Light → C<0.5 ? 2SC : 1-2(1-S)(1-C); Difference → |S-C|). Output straight = `mix(B, S, mix_with_original/100)`, clamped; alpha = source alpha, RGB premultiplied.

## Alpha, colour, diagnostics and early-outs

Source alpha is preserved. RGB is unpremultiplied when alpha > 1e-6, processed straight, then re-premultiplied. Opaque footage yields an opaque colorized noise map. There are no diagnostic views; use modes/presets plus `mix_with_original` to inspect.

Early-outs: when `mix_with_original >= 99.999`, `nms_noise_pass` skips all noise evaluation (writes 0.5), `nms_sharp_pass` is a copy, and the final shader returns the clamped source immediately. When Sharpen is off (or amount ~0 / radius ~0), the sharpen pass takes the single-tap copy path. `gpu_rendering` is metadata only.

## Caps, approximations and fuel

- **Capped octaves**: Octaves are rounded and clamped 1..8. Only terms up to N are evaluated in `nms_fbm`. Eroded Terrain uses `min(N,3)` for its warp layer; Cracks uses `min(N,3)` for the fissure field. Frequency Step 1..3 and Detail Strength 0..100 map to gain 0.2..0.85, so the series always converges and is normalized.
- **Fuel**: typical Cloudy/Smooth at the default 5 octaves evaluates 5 3D value-noise calls per pixel (plus 1 cheap sharpen-pass copy read). Worst case is Eroded Terrain + Cracks at Octaves 8: 3 warp + 8 base + 3 crack = 14 `noise3` calls per pixel. Organic Cells uses one `worley2` call. With Sharpen enabled, the sharpen pass adds 4 bilinear noise-pass reads per pixel. Two float passes plus final shader; no unbounded loops or neighborhood kernels. Default 1080p work is well below the 2e9 hard fuel cap; worst-case 14 noise calls/pixel at 1080p is the heavy path and may approach the cap on low-fuel hosts. No manifest fuel override exists.
- **Approximations**: the vendor's 3D noise generator, default look, exact loop animation and sharpening kernel are unpublished.
  - Noise is a clean-room 3D value-noise fbm with configurable lacunarity/gain; Bubbly is a billow transform of one fbm; Eroded Terrain is a domain-warped fbm mixed with ridged detail; Sharp Ridges is a ridged fbm with power shaping.
  - Organic Cells uses 2D Worley F1 at z0-offset coordinates blended with 3D noise; Cracks is a narrow dark mask from a second low-octave fbm field.
  - Auto loop traverses a closed circular path in noise coordinates (plus optional continuous drift). With Auto Drift = 0 the morphing loop is seamless at Loop Duration; non-zero Auto Drift pans continuously and is therefore not spatially periodic. Manual mode ignores Auto Drift/Loop Duration and uses Evolution/Offsets (intended for keyframing).
  - Swirl uses an exponential radial falloff; Terrace steps are contour posterization with smoothstep edges; Bias uses a sin(πv) midtone push; Gradient hue/saturation/lightness are YIQ approximations of HSL, not a full HSL round-trip. Sharpen is a 5-tap cross unsharp mask, not a radius-sized Gaussian unsharp. The vendor's interactive gradient editor is represented by a typed 2..8-stop gradient param. GPU Rendering does not alter output (NinoCut f32).
- **Gradient / colour stops**: default gradient is black to white; presets supply 2..5 stop ramps. Gradient alpha stops are ignored; output alpha always equals source alpha.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| type | enum | Cloudy | Cloudy, Bubbly, Eroded Terrain, Sharp Ridges | Noise | Underlying noise algorithm. |
| texture_style | enum | Smooth | Smooth, Blocky, Organic Cells, Cracks | Noise | Structural shaping of the noise field. |
| terrain_offset | float | 0 | -100..100 % | Noise | Shifts tonal threshold/elevation by ×0.45. |
| pattern_size | float | 25 | 1..100 % | Noise | Feature size: coordinate scale 0.605..11.0. |
| octaves | int | 5 | 1..8 | Noise | Number of fbm octaves (capped). |
| frequency_step | float | 2 | 1..3 x | Noise | Lacunarity between octaves. |
| detail_strength | float | 50 | 0..100 % | Noise | Octave gain 0.2 + 0.65 × value/100. |
| seed | int | 0 | 0..99999 | Noise | Deterministic seed (mod 97 × 0.73 + base seeds). |
| swirl | float | 0 | -360..360 degrees | Shape | Center twist; 0 = off. |
| swirl_depth | float | 50 | 0..100 % | Shape | Swirl depth/falloff factor. |
| terrace_steps | int | 0 | 0..24 | Shape | Discrete contour levels; 0 = off. |
| terrace_smoothness | float | 50 | 0..100 % | Shape | Step transition softness (0 hard, 100 smooth S-curve). |
| input_black | float | 0 | 0..1 | Adjust | Input noise level mapped to black. |
| input_white | float | 1 | 0..1 | Adjust | Input noise level mapped to white. |
| field | float | 100 | 0..200 % | Adjust | Range/contrast around 0.5 before remaining adjustments. |
| invert | bool | false | true/false | Adjust | Reverses tonal values. |
| bias | float | 0 | -100..100 % | Adjust | Sin(πv) midtone push toward brighter/darker. |
| gain | float | 0 | -100..100 % | Adjust | Separation around 0.5: multiplier 1 + value/100. |
| gamma | float | 1 | 0.1..4 x | Adjust | Midtone gamma v^(1/gamma). |
| output_black | float | 0 | 0..1 | Adjust | Minimum output level. |
| output_white | float | 1 | 0..1 | Adjust | Maximum output level. |
| sharpen_enabled | bool | false | true/false | Sharpen | Enables 5-tap cross unsharp mask. |
| sharpen_amount | float | 100 | 0..500 % | Sharpen | Unsharp strength (×0.35 factor). |
| sharpen_radius | float | 2 | 0..20 px | Sharpen | Neighbor distance for the 5-tap cross. |
| gradient | gradient | #000000 → #ffffff | 2..8 stops | Color | Noise-to-color gradient ramp. |
| gradient_hue | float | 0 | -180..180 degrees | Color | YIQ chroma hue rotation. |
| gradient_saturation | float | 100 | 0..200 % | Color | Chroma saturation scaling. |
| gradient_lightness | float | 0 | -100..100 % | Color | Blend toward black/white. |
| animation_mode | enum | Loop (Auto) | Loop (Auto), Manual (Keyframe) | Animation | Auto loop or manual keyframed evolution. |
| morph_amount | float | 50 | 0..100 % | Animation | Auto circular radius or Manual evolution scale. |
| loop_duration | float | 4 | 0.1..60 seconds | Animation | Auto loop cycle duration. |
| auto_drift_x | float | 0.05 | -5..5 tiles/s | Animation | Auto-mode horizontal drift. |
| auto_drift_y | float | 0 | -5..5 tiles/s | Animation | Auto-mode vertical drift. |
| evolution | float | 0 | -50..50 | Animation | Manual-mode 3D noise state. |
| offset_x_tiles | float | 0 | -20..20 tiles | Animation | Horizontal pattern offset. |
| offset_y_tiles | float | 0 | -20..20 tiles | Animation | Vertical pattern offset. |
| mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference | Blend | Apply mode over the source. |
| mix_with_original | float | 0 | 0..100 % | Blend | 0 = noise composite, 100 = original source. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Blend | Compatibility control; no visual effect in f32. |

Inputs: none. Output: RGBA8 at source dimensions.

## Presets

| Preset | Description |
| --- | --- |
| cloudy_drift | Monochrome Cloudy noise drifting gently horizontally in a seamless auto loop. |
| bubbly_cells | Bubbly Organic Cells swirled 35° with a three-stop icy blue gradient. |
| eroded_terrain | Eroded Terrain with warm earth gradient, sharpening and Overlay at Mix 25. |
| sharp_ridges_gold | Molten gold Sharp Ridges with crisp sharpening and Screen at Mix 20. |
| cracked_stone | Cool gray cracked stone with swirl, sharpening and Overlay at Mix 30. |
| plasma_palette | Strongly swirled Cloudy plasma with a five-stop violet/magenta/amber/cyan gradient. |
| manual_morph | Manual (Keyframe) mode starting at Evolution 2.5 with Morph Amount 75. |
| terrace_contours | Seven-terrace Bubbly contour map with teal gradient and vertical auto drift. |

Animatable parameters are all floats/ints/bools marked animatable (gradient and static enums/bools are not). In Manual mode keyframe `evolution` and offsets; in Auto mode keyframe `morph_amount`, `loop_duration`, drift, or gradient controls.

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_noise_map_studio' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_noise_map_studio' --out 'D:/fx/ninocut-fx-test/wave20/bcc_noise_map_studio/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-noise-map-studio/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
