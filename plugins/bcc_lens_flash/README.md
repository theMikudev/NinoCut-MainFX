# BCC Lens Flash

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flash` — a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Flash** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-lens-flash.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input dissolve-style transition covered by a large, bright, auto-animating lens flare that obscures the dissolve between `source` and `to`. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** Completion (or Auto progress) at 0/100 returns source/nearest `to` before envelope, grade, flare or loops.
2. **Flash envelope & dissolve.** Flash Ease In/Mid/Out shape `env = pow(4u(1-u), 1+FlashEaseMid)` with squared ease blends. The underlying dissolve uses `D = clamp(0.5 + (p-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Color Group.** Brightness Peak, Contrast Peak and Saturation Peak (100 neutral) are gain/contrast/saturation factors interpolated from neutral by the flash envelope.
4. **Source Point & flicker.** Position Start/End XY (normalized) are mapped to pixels and combined by Source Point Animation (Start -> End, End -> Start, static Start, static End). Flicker is two deterministic sinusoids seeded by Flicker Seed and advancing with `time*FlickerSpeed`, producing a clamped brightness multiplier in 0.05..2.0. Flare Intensity x envelope x flicker drives all light; Flare Scale sets the flare pixel scale.
5. **Core and ring.** The core is three closed-form Gaussians/exponential halos (radii 0.085, 0.30 and 0.85 of Flare Scale x shorter side). Ring Radius (percent of half the shorter side) draws a Gaussian ring tinted Ring Color weighted by Ring Intensity.
6. **Rays Group.** Spreading rays use angular lobes `pow(max(cos(theta*count + rot), 0), exp)` around the source with exponential radial length; Straight rays use periodic parallel cosine stripes across the rotated perpendicular coordinate, enveloped along the parallel axis. Rays Width controls lobe broadness, Rays Scale controls length, Shimmer Amount/Speed twinkle per-ray length using deterministic hash1 per ray id. Ray color blends 50% toward Flare Color.
7. **Chroma Fan Group.** Two split-prism arcs centered on opposite sides of the light use angular distance to arc centers; Spread sets arc coverage, Density turns discrete spectral spikes into a solid hoop at 100, Color Offset interpolates from monochrome Flare Color (0) to a full cosine RGB spectrum (10). Radial Offset/Scale place a Gaussian radial band; Cycle controls ring modulation frequency (smaller cycle = more, closer rings); Noise adds direct `noise2` modulation; Angle rotates the fan and advances deterministically over time/progress.
8. **Lens Spots Group.** When enabled, a bounded loop (count clamped 0..32) places ghost spots along the flare -> frame-center axis (t = 0.35..2.35 with small hashed scatter). Spots fade with radial distance using Illumination Radius and Radius Fall Off, and scale with the flash envelope. Shapes: Circle (soft disc), Polygon (regular N-gon with Polygon Sides and Roundness morphing to circle), or Orbs Texture (direct noise and concentric bubble pattern). Each spot adds a tinted soft fill and a Gaussian outline controlled by Outline Intensity/Thickness/Feathering.
9. **Composite.** All light is added over the graded dissolve; output alpha is base alpha plus 0.75 x light luminance (clamped), RGB clamped to output alpha.

### Clean-room approximations and limitations

- Documentation lists 39 controls/notes in 5 groups plus working controls, with no defaults, ranges, formulas or presets. Defaults, bounds and all flare geometry/light equations are clean-room choices.
- The official prose for Flare Intensity and Flare Scale appears transposed; this plugin follows the control names: `flare_intensity` is brightness (0..400%) and `flare_scale` is size (0.1..4x).
- The HUD-only `View Ease Curve` control and Continuum shared host controls are omitted.
- Chroma fan noise is direct value noise; spots and fan are procedural approximations, not host-identical split-prism optics. In Lens Spots Group, "Polygon Sides" and "Polygon Roundness" only affect Polygon shape; illumination falloff is an exponential power law.
- Auto animation uses NinoCut sequence length (duration x fps). The flare is additive only (no undocumented Mix With Original control).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main |
| `animation` | enum | Percent Done | Percent Done, Auto | Main |
| `source_point_animation` | enum | Start -> End | Start -> End, End -> Start, Start, End | Main |
| `position_start` | vec2 | [0.22, 0.38] | normalized XY | Main |
| `position_end` | vec2 | [0.78, 0.62] | normalized XY | Main |
| `flare_intensity` | float | 100 | 0..400 percent | Main |
| `flare_scale` | float | 1 | 0.1..4 x | Main |
| `flare_color` | color | #fff1d0 | color | Main |
| `flicker_amount` | float | 12 | 0..100 percent | Main |
| `flicker_speed` | float | 2 | 0..20 x | Main |
| `flicker_seed` | float | 1 | 0..9999 | Main |
| `ring_intensity` | float | 55 | 0..300 percent | Main |
| `ring_radius` | float | 35 | 0..200 percent | Main |
| `ring_color` | color | #9fd8ff | color | Main |
| `rays_intensity` | float | 85 | 0..400 percent | Rays Group |
| `rays_scale` | float | 1 | 0.1..4 x | Rays Group |
| `rays_color` | color | #ffd7a0 | color | Rays Group |
| `rays_width` | float | 22 | 0..100 percent | Rays Group |
| `rays_count` | int | 14 | 3..64 | Rays Group |
| `rays_type` | enum | Spreading | Straight, Spreading | Rays Group |
| `shimmer_amount` | float | 25 | 0..100 percent | Rays Group |
| `shimmer_speed` | float | 2 | 0..20 x | Rays Group |
| `chroma_fan_intensity` | float | 55 | 0..300 percent | Chroma Fan Group |
| `chroma_fan_scale` | float | 1 | 0.1..4 x | Chroma Fan Group |
| `chroma_fan_spread` | float | 55 | 0..100 percent | Chroma Fan Group |
| `chroma_fan_density` | float | 55 | 0..100 percent | Chroma Fan Group |
| `chroma_fan_angle` | float | 0 | -360..360 degrees | Chroma Fan Group |
| `chroma_fan_radial_offset` | float | 25 | 0..200 percent | Chroma Fan Group |
| `chroma_fan_noise` | float | 20 | 0..100 percent | Chroma Fan Group |
| `chroma_fan_color_offset` | float | 6 | 0..10 offset | Chroma Fan Group |
| `chroma_fan_cycle` | float | 2 | 0.25..8 x | Chroma Fan Group |
| `lens_spots_on` | bool | true | bool | Lens Spots Group |
| `lens_spot_count` | int | 8 | 0..32 | Lens Spots Group |
| `lens_spots_intensity` | float | 55 | 0..300 percent | Lens Spots Group |
| `lens_spots_brightness` | float | 100 | 0..300 percent | Lens Spots Group |
| `illumination_radius` | float | 60 | 0..200 percent | Lens Spots Group |
| `radius_falloff` | float | 45 | 0..100 percent | Lens Spots Group |
| `lens_spots_shape` | enum | Circle | Circle, Polygon, Orbs Texture | Lens Spots Group |
| `polygon_sides` | int | 6 | 3..12 | Lens Spots Group |
| `polygon_roundness` | float | 35 | 0..100 percent | Lens Spots Group |
| `outline_intensity` | float | 45 | 0..300 percent | Lens Spots Group |
| `outline_thickness` | float | 12 | 0..100 percent | Lens Spots Group |
| `outline_feathering` | float | 35 | 0..100 percent | Lens Spots Group |
| `brightness_peak` | float | 110 | 0..200 percent | Color Group |
| `contrast_peak` | float | 108 | 0..200 percent | Color Group |
| `saturation_peak` | float | 106 | 0..200 percent | Color Group |
| `flash_ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `flash_ease_mid` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `flash_ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling (filter 0, clamp wrap).

## Presets

Nine presets: `start`, `quarter_glow`, `half_lens_flash`, `spreading_star`, `straight_rays`, `rainbow_fan`, `orb_spots`, `warm_reverse`, `full`.

## Fuel and performance

Single pass, no buffers/passes. At most two nearest base image taps (`source` + `to`, 8 channel reads). Core, ring, rays and chroma fan are closed-form with a fixed number of trig/exp calls and no loops. Lens Spots is the only loop, bounded to 32 iterations and skipped when off/count 0/zero intensity and outline. Each spot uses hash1, hypot, smoothstep, exp and (for Orbs Texture only) one noise2 call. Endpoints skip all work. Deterministic, non-temporal, comfortably inside 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flash' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flash' --out 'D:\fx\ninocut-fx-test\wave14\bcc_lens_flash\plugin.wasm' --no-package --json
```

MIT License.
