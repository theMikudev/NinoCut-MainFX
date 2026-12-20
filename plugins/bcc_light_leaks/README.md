# BCC Light Leaks

NinoCut MainFX effect `com.themikudev.mainfx.bcc_light_leaks` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Light Leaks** (BCC Transitions), implemented only from the public control list in `research/parts/third_continuum.md`. No third-party code, binaries, texture assets or presets were used.

## Behavior

BCC+ Light Leaks imitates light leaking through camera gaps and partly exposing film or sensor, with up to four stacked leak generators and global Geometry/Stylize controls (51 documented controls in 3 groups). This clean-room effect uses fully procedural textures (no image assets) and preserves the four-generator stack plus the global control set in 49 typed parameters. Output is premultiplied RGBA8 at source dimensions.

1. **Early-out.** Zero opacity or exposure, Mix=0, or all four generators disabled copies the source exactly. Disabled generators and generators with zero opacity are skipped inside the loop.
2. **Geometry Group.** Position, Rotation and Scale Master/X/Y transform pixel coordinates around Position into a shared map space. Each generator derives deterministic per-generator rotation, scale, anchor offset and noise phase from Random Seed and its index, so all four maps move together under the master transform while remaining visually distinct.
3. **Generator stack.** A bounded 4-iteration loop evaluates each enabled generator: optional shape mask (None = full field, Ellipse = closed soft feather, Parabola = open parabolic band with horizontal limits), one animated fbm2 texture remapped by Texture Amplitude/Offset/Frequency/Aspect/Detail, a smoothstep threshold cutoff controlled by its Threshold and Blur Master, and a glow halo approximation (wider threshold softening gated by Glow Threshold and scaled by Glow Intensity/Radius). Contributions are summed and soft-saturated with `1 - exp(-acc * 1.1)`.
4. **Color.** The combined level indexes a Start -> Mid -> End gradient using Mid Color Position, then Saturation (around luma) and Hue rotation (YIQ) are applied.
5. **Flicker.** Flicker Amount/Speed/Randomness modulate leak exposure using a deterministic mix of sine and value noise driven by host time; Texture Mutation Rate evolves the fbm2 fields.
6. **Composite.** Leak light is scaled by Exposure, Flicker and Opacity, normalized into a premultiplied layer with alpha = max channel, and composited over the source with the selected Blend Mode (Screen, Add, Normal, Lighten, Overlay, Soft Light), interpolated against Normal by Blend Mix. `use_source_alpha` off expands alpha where leaks are visible; on preserves the original alpha (RGB is blended in straight space and re-premultiplied by source alpha). Mix with Original blends back to the source.

### Clean-room approximations and limitations

- Official documentation lists 51 controls including per-generator Shape, Position, Rotation, Scale X/Y, Threshold, Start/Mid/End Color, Mid Color Position, Blur, Opacity, Texture Amplitude/Offset/Frequency/Aspect/Detail, individual Enable/View Shape and shared GPU/OSC/HUD controls. This clean-room plugin implements four enable toggles, four shape enums, per-generator opacity and threshold, and shared generator-style controls for shape geometry, scale, rotation, palette and texture parameters. **Per-generator distinct palettes, positions, rotations, scales, blurs and texture settings are not individually exposed**; generator variation is derived deterministically from Random Seed and index.
- Blur X/Blur Y are not separate parameters: Blur Master widens threshold feather and shape masks, while Scale X/Y provide axis-specific stretching. Glow is approximated analytically by a wider low-contrast threshold band gated by Glow Threshold, not by a separable post-blur pass. Flicker randomness is deterministic value noise on host time, not a random number generator.
- Defaults, ranges, formulas, texture data and presets are not published by Boris FX. All numeric choices, procedural fbm2 fields, shape geometry, palette mapping and blend formulas are original clean-room approximations.
- View Shape, OSC/HUD, GPU Rendering, Mocha/Pixel Chooser and Compare Mode host controls are omitted.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `position` | vec2 | [0.5,0.5] |   | Geometry Group | Combined X/Y anchor of the leak map in normalized image coordinates (0..1). Moving it translates all enabled generators together. |
| `rotation` | float | 0 | -180..180 degrees | Geometry Group | Rotates the combined leak map around Position. |
| `scale_master` | float | 1 | 0.1..4 x | Geometry Group | Uniform scale of the combined leak map around Position. |
| `scale_x` | float | 1 | 0.1..4 x | Geometry Group | Horizontal-only scale of the combined leak map. |
| `scale_y` | float | 1 | 0.1..4 x | Geometry Group | Vertical-only scale of the combined leak map. |
| `opacity` | float | 75 | 0..100 percent | Stylize Group | Overall opacity of the combined leak map as it is applied over the input clip. |
| `exposure` | float | 110 | 0..400 percent | Stylize Group | Light exposure of the leak map: scales both opacity and color brightness of the generated light. |
| `hue` | float | 0 | -180..180 degrees | Stylize Group | Rotates the hue of the combined leak map. |
| `saturation` | float | 100 | 0..200 percent | Stylize Group | Saturation of the combined light leak (100 = neutral, 0 = monochrome). |
| `blur_master` | float | 25 | 0..100 percent | Stylize Group | Softens the leak map: widens threshold transitions, shape-mask feather and glow spread. 0 gives crisp leak edges. |
| `glow_intensity` | float | 45 | 0..300 percent | Stylize Group | Intensity of the soft glow approximation added around bright leak regions. |
| `glow_radius` | float | 35 | 0..100 percent | Stylize Group | Radius/width over which the glow spreads into surrounding regions of the leak map. |
| `glow_threshold` | float | 45 | 0..100 percent | Stylize Group | Pixel level above which glow is applied: 0 applies glow everywhere, 100 applies glow nowhere. |
| `flicker_amount` | float | 12 | 0..100 percent | Stylize Group | Intensity of exposure flickering added on top of the normal texture evolution. |
| `flicker_speed` | float | 2.5 | 0..20  | Stylize Group | Speed of the exposure flicker relative to host time. |
| `flicker_randomness` | float | 50 | 0..100 percent | Stylize Group | 0 uses a steady sine flicker; higher values mix in deterministic random flicker evolution. |
| `texture_mutation_rate` | float | 0.8 | 0..10  | Stylize Group | Rate at which the procedural texture auto-animates over host time. |
| `random_seed` | float | 23 | 0..999  | Stylize Group | Deterministic seed for generator transform, texture phase and noise pattern. |
| `use_source_alpha` | bool | false |   | Stylize Group | Enabled: output keeps the original alpha channel. Disabled: the leak map expands alpha in regions where leaks are visible. |
| `blend_mode` | enum | "Screen" |   | Stylize Group | Apply mode used to blend the leak map with the original image. |
| `blend_mix` | float | 100 | 0..100 percent | Stylize Group | Blends between the selected Apply Mode and Normal apply mode (0 = Normal, 100 = full selected mode). |
| `mix_with_original` | float | 100 | 0..100 percent | Stylize Group | Shared Continuum blend back toward the untouched source (0 = original, 100 = fully filtered). |
| `gen1_enable` | bool | true |   | Generator Groups | Enable or disable leak generator 1. |
| `gen2_enable` | bool | true |   | Generator Groups | Enable or disable leak generator 2. |
| `gen3_enable` | bool | false |   | Generator Groups | Enable or disable leak generator 3. |
| `gen4_enable` | bool | false |   | Generator Groups | Enable or disable leak generator 4. |
| `gen1_shape` | enum | "Ellipse" |   | Generator Groups | Shape mask for generator 1: None (full field), Ellipse (closed soft region) or Parabola (open parabolic band). |
| `gen2_shape` | enum | "Parabola" |   | Generator Groups | Shape mask for generator 2. |
| `gen3_shape` | enum | "Ellipse" |   | Generator Groups | Shape mask for generator 3. |
| `gen4_shape` | enum | "Ellipse" |   | Generator Groups | Shape mask for generator 4. |
| `gen1_opacity` | float | 110 | 0..200 percent | Generator Groups | Peak opacity contribution of generator 1. |
| `gen2_opacity` | float | 95 | 0..200 percent | Generator Groups | Peak opacity contribution of generator 2. |
| `gen3_opacity` | float | 85 | 0..200 percent | Generator Groups | Peak opacity contribution of generator 3. |
| `gen4_opacity` | float | 85 | 0..200 percent | Generator Groups | Peak opacity contribution of generator 4. |
| `gen1_threshold` | float | 30 | 0..100 percent | Generator Groups | Texture cutoff for generator 1: below this level the leak is transparent, above it the leak contributes light. |
| `gen2_threshold` | float | 34 | 0..100 percent | Generator Groups | Texture cutoff for generator 2. |
| `gen3_threshold` | float | 30 | 0..100 percent | Generator Groups | Texture cutoff for generator 3. |
| `gen4_threshold` | float | 30 | 0..100 percent | Generator Groups | Texture cutoff for generator 4. |
| `start_color` | color | "#1a0602" |   | Generator Groups | Color of the darker/transparent regions of the leak map (gradient start). |
| `mid_color` | color | "#ff5a1e" |   | Generator Groups | Color of the midtone leak regions. |
| `end_color` | color | "#fff1c4" |   | Generator Groups | Color of the brightest leak regions (gradient end). |
| `mid_color_position` | float | 50 | 0..100 percent | Generator Groups | Shifts the relative spacing of the leak color gradient between Start, Mid and End colors. |
| `generator_scale` | float | 1 | 0.1..4 x | Generator Groups | Base scale for individual generators before per-generator deterministic variation. |
| `generator_rotation` | float | 0 | -180..180 degrees | Generator Groups | Base rotation offset for individual generators relative to the master map. |
| `texture_amplitude` | float | 100 | 0..200 percent | Generator Groups | Increases contrast of the raw texture map for sharper, more extreme leak gradients. |
| `texture_offset` | float | 0 | -100..100 percent | Generator Groups | Shifts raw texture levels up or down to control how much of the map falls above threshold. |
| `texture_frequency` | float | 12 | 1..100  | Generator Groups | Rate at which the texture changes with respect to image size; higher values create smaller patterns. |
| `texture_aspect` | float | 1 | 0.25..4 x | Generator Groups | Relative horizontal/vertical stretch of the texture pattern. |
| `texture_detail` | float | 4 | 1..8  | Generator Groups | FBM octave count / complexity of the procedural leak texture. |

## Inputs and output

- Implicit `source` RGBA8 premultiplied input only; no extra inputs are declared.
- Output `rgba8`, dimensions `same` as source. With `use_source_alpha` off, alpha expands with leak light; with it on, source alpha is preserved and RGB is re-premultiplied by it.

## Presets

- `warm_film_burn`: Warm orange-gold edge burn with two generators and gentle flicker.
- `cool_edge_leak`: Blue/cyan camera-gap leak with three generators and cool color grade.
- `double_generator_gold`: All four generators stacked into a rich golden double exposure leak.
- `quick_flicker_flash`: Bright, fast-flickering Add leak for flash frames and transitions.
- `subtle_vignette_bleed`: Soft, quiet bleed from one generator with restrained exposure.
- `overlay_vintage`: Vintage Overlay leak mixed back toward Normal for faded film texture.

## Fuel and performance

Single pass, no named passes, buffers, texture inputs or state. The generator loop runs at most 4 iterations; each active generator performs one bounded `fbm2` (detail clamped 1..8) plus a handful of trig/hash/shape operations. Disabled or zero-opacity generators are skipped entirely. Flicker uses a single `noise1` call when active. Early-outs skip everything when opacity/exposure/mix is zero or no generator is enabled. No recursion, texture fetches, or unbounded loops.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_light_leaks' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_light_leaks' --out 'D:\fx\ninocut-fx-test\wave12\bcc_light_leaks\plugin.wasm' --no-package --json
```

MIT License.
