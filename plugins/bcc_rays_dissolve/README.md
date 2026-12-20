# BCC Rays Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rays_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Rays Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

1. **Exact endpoints.** Completion (or Auto progress) at 0 copies the source; 100 returns the nearest `to` pixel before any ray, glow, noise or grade work.
2. **Eased progress & envelope.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`; the dissolve mixes `source` and `to` by eased progress. The ray/glow intensity is enveloped by the bell `4u(1-u)`, so rays appear automatically around mid-transition.
3. **Animated light source.** Source Point Animation = Source uses the static `source` point; Start -> End interpolates from `source_start` to `source_end` with Source Ease blending linear and smoothstep motion. Rays Group `position` offsets that point around [0.5, 0.5] (effective origin = source point + position - 0.5).
4. **Ray gather.** From the current pixel the shader marches 10 bounded nearest taps per clip (source and `to`) back toward the light source with Length, quarter-phase-free exponential weight `(1-f)^1.6`, and angular jitter driven by Blur and a deterministic hash of Threshold. Each tap thresholds colour luminance (Threshold + Blur softness) and/or its alpha according to Rays From Alpha (Color, Alpha, Color and Alpha), producing colour-ray energy. The outgoing energy `(1-d)` and incoming energy `d` are summed, tinted by Color, multiplied by Brightness, Rays opacity, the bell envelope and texture/shimmer modulation.
5. **Light Source Group.** A two-lobe super-Gaussian glow at the moving light-source point is added, scaled by Brightness and Size (radius as a share of the shorter frame side).
6. **Texture & Shimmer.** Texture uses two deterministic `noise2` lookups keyed by ray angle and radius (Size, Phase). Shimmer uses `noise2` keyed by pixel position, Shimmer Phase and eased progress (no ambient clock).
7. **Composition & grade.** Base dissolve alpha and colour are mixed by eased progress; rays/glow are added with visibility `mix(1, 1-base_alpha, rays_under_source/100)`. The combined premultiplied result is graded by the Color Correct group (affects clips, rays and glow) and clipped to alpha.

**Color Correct group.** Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green and Blue are applied to the active transition clips; borders are composited afterwards and stay ungraded.

### Clean-room approximations and limitations

- Documentation lists 31 controls across 8 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds, the 10-tap gather, jitter hash and glow model are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- The Rays Group Position point is treated as an offset from the Source Point Group origin so both documented controls remain meaningful; with its default [0.5, 0.5] it does not shift the source point.
- Rays From Alpha offers three clean-room modes (Color, Alpha, Color and Alpha); the doc does not enumerate its mode list.
- Shimmer animates from eased transition progress deterministically instead of a free-running clock; alpha rays use only the alpha channel, not premultiplied colour.
- Auto animation uses NinoCut sequence length (duration x fps).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `source_point_animation` | enum | Source | Source, Start -> End | Source Point Group |
| `source` | vec2 | [0.5, 0.52] | vec2 XY | Source Point Group |
| `source_start` | vec2 | [0.22, 0.42] | vec2 XY | Source Point Group |
| `source_end` | vec2 | [0.78, 0.58] | vec2 XY | Source Point Group |
| `source_ease` | float | 30 | 0..100 | Source Point Group |
| `position` | vec2 | [0.5, 0.5] | vec2 XY | Rays Group |
| `length` | float | 90 | 10..200 | Rays Group |
| `ray_brightness` | float | 120 | 0..400 | Rays Group |
| `color` | color | #fff1d0 | color | Rays Group |
| `blur` | float | 25 | 0..100 | Rays Group |
| `threshold` | float | 55 | 0..100 | Rays Group |
| `light_brightness` | float | 110 | 0..400 | Light Source Group |
| `light_size` | float | 30 | 0..100 | Light Source Group |
| `texture_amount` | float | 15 | 0..100 | Texture Group |
| `texture_size` | float | 30 | 1..100 | Texture Group |
| `texture_phase` | float | 0 | -360..360 | Texture Group |
| `shimmer_amount` | float | 12 | 0..100 | Shimmer Group |
| `shimmer_phase` | float | 0 | -360..360 | Shimmer Group |
| `rays_opacity` | float | 85 | 0..100 | Opacity Group |
| `rays_from_alpha` | enum | Color | Color, Alpha, Color and Alpha | Alpha Group |
| `rays_under_source` | float | 0 | 0..100 | Alpha Group |
| `hue` | float | 0 | -180..180 | Color Correct |
| `saturation` | float | 100 | 0..400 | Color Correct |
| `brightness` | float | 0 | -100..100 | Color Correct |
| `contrast` | float | 100 | 0..400 | Color Correct |
| `gamma` | float | 1 | 0.1..4 | Color Correct |
| `temperature` | float | 0 | -100..100 | Color Correct |
| `cyan_magenta` | float | 0 | -100..100 | Color Correct |
| `red` | float | 100 | 0..400 | Color Correct |
| `green` | float | 100 | 0..400 | Color Correct |
| `blue` | float | 100 | 0..400 | Color Correct |
| `ease_in` | float | 0 | 0..100 | Animation Tuning group |
| `ease_out` | float | 0 | 0..100 | Animation Tuning group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling only.

## Presets

8 presets:

- **`start`** - 0%: source only.
- **`half_rays`** - 50% classic warm light rays with glow and travelling source point.
- **`travelling_light`** - 50% Start -> End light source sweep from lower-left to upper-right with strong texture.
- **`rose_gold_burst`** - 50% Add-like golden rays with rose grade, long rays and large soft source.
- **`cool_streaks`** - 50% cyan streaks with cool grade, short rays and a sharp source.
- **`alpha_rays`** - 50% rays generated from alpha with Rays Under Source = 100 and no glow.
- **`soft_dissolve`** - 50% very soft low-intensity rays over a plain dissolve.
- **`full`** - 100%: to image only.

## Fuel and performance

Single pass, no buffers or named passes. Active pixels run one fixed 10-iteration loop with 2 clips x 4 channel nearest taps per iteration (80 channel reads, 20 sample coordinates) plus 2 centre taps; the loop is skipped when brightness/opacity/dist are degenerate. Texture and shimmer use 3 bounded noise2 calls, glow uses 2 exp calls. Endpoints skip all work. Deterministic and comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rays_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rays_dissolve' --out 'D:\fx\ninocut-fx-test\wave18\bcc_rays_dissolve\plugin.wasm' --no-package --json
```

MIT License.
