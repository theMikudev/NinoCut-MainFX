# BCC Lens Flare Spiked

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flare_spiked` — a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Flare Spiked** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-lens-flare-spiked.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input dissolve-style transition covered by an auto-animating, star-shaped spiked lens flare with polygon ghosts, a tapered stripe and a multi-color chroma fan.

1. **Exact endpoints.** Completion (or Auto progress) at 0/100 returns source/nearest `to` before envelope, grade, flare, ghosts or loops.
2. **Flash envelope & dissolve.** Flash Ease In/Mid/Out shape `env = pow(4u(1-u), 1+FlashEaseMid)`; the underlying dissolve uses `D = clamp(0.5 + (p-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Color Group.** Brightness Peak, Contrast Peak and Saturation Peak (100 neutral) are gain/contrast/saturation factors interpolated by the envelope.
4. **Source Point, Pivot & flicker.** Position Start/End XY and Pivot Point are normalized frame coordinates mapped to pixels. Source Point Animation selects Start -> End, End -> Start, static Start or static End. Flicker is two seeded deterministic sinusoids driven by `time*FlickerSpeed`. Flare Intensity x envelope x flicker drives all light; Flare Scale scales the star, ghost sizes and stripe.
5. **Spiked core.** The star at the moving source is built from direct angular spikes: `cos(4*theta)^14` (four long axes), `cos(8*theta+0.4)^26` (sixteen finer spikes) and `cos(2*theta+0.2)^40` (four long cardinal spikes) over two exponential radial envelopes, plus three Gaussian/exponential core halos. It rotates slowly with time and transition progress.
6. **Polygons Group.** A bounded loop (count clamped 0..12) places regular polygon ghosts at `t = 0.55 + ((k+0.5)/count)*1.7` along the pixel axis from the current light position to Pivot Point. Each ghost has hashed size and rotation, is drawn as a soft-edged pentagon or hexagon via angular folding, and adds Polygon Color weighted by Polygon Intensity, envelope, flicker and hash.
7. **Stripe Group.** A tapered stripe passes through the current light center at Stripe Angle. Its width follows Stripe Softness, narrows toward the tips, bulges at its middle with Stripe Intensity, and its profile falls off exponentially in length and perpendicular distance. Length is Stripe Length percent of 0.475 x shorter side x Flare Scale per half.
8. **Chroma Fan Group.** Two opposite split-prism arcs surround the light center. Spread sets arc coverage, Density turns spectral spikes into a solid hoop at 100, Radial Offset/Scale position and size the Gaussian radial band, and Angle rotates the fan (with slow deterministic time/progress advance). Color is a full-spectrum cosine RGB wheel blended 75% with Flare Color tint.
9. **Composite.** All light is added over the graded dissolve; alpha becomes base alpha plus 0.75 x light luminance (clamped) and RGB is clamped to output alpha.

### Clean-room approximations and limitations

- Documentation lists 26 controls/notes in 5 groups plus working controls, with no defaults, ranges, formulas or presets. Defaults, bounds and all flare/ghost/fan equations are clean-room choices.
- The official prose for Flare Scale Peak and Flare Intensity appears transposed; this plugin treats `flare_scale` as the size multiplier and `flare_intensity` as overall brightness (0 dims to nothing).
- The Stripe Group has no exposed position control in the documented list, so the stripe is centered on the current flare light rather than independently placed anywhere along the Light-to-Pivot axis. Polygon ghost sizes, spacing, rotation and polygon edge softness have no documented controls and use deterministic clean-room values.
- The HUD-only `View Ease Curve` control and Continuum shared host controls are omitted. Chroma fan uses a fixed full-spectrum wheel (no color-offset control in this effect).
- Auto animation uses NinoCut sequence length (duration x fps). Flare is additive only.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main |
| `animation` | enum | Percent Done | Percent Done, Auto | Main |
| `source_point_animation` | enum | Start -> End | Start -> End, End -> Start, Start, End | Main |
| `position_start` | vec2 | [0.30, 0.35] | normalized XY | Main |
| `position_end` | vec2 | [0.70, 0.65] | normalized XY | Main |
| `pivot_point` | vec2 | [0.5, 0.5] | normalized XY | Main |
| `flare_scale` | float | 1 | 0.1..4 x | Main |
| `flare_intensity` | float | 100 | 0..400 percent | Main |
| `flare_color` | color | #fff1d0 | color | Main |
| `flicker_amount` | float | 12 | 0..100 percent | Main |
| `flicker_speed` | float | 2 | 0..20 x | Main |
| `flicker_seed` | float | 1 | 0..9999 | Main |
| `polygon_color` | color | #ffb86b | color | Polygons Group |
| `polygon_intensity` | float | 55 | 0..300 percent | Polygons Group |
| `polygon_scale` | float | 1 | 0.1..4 x | Polygons Group |
| `polygon_count` | int | 3 | 0..12 | Polygons Group |
| `polygon_shape` | enum | Hexagon | Pentagon, Hexagon | Polygons Group |
| `stripe_color` | color | #ffe0a8 | color | Stripe Group |
| `stripe_intensity` | float | 55 | 0..300 percent | Stripe Group |
| `stripe_angle` | float | 0 | -360..360 degrees | Stripe Group |
| `stripe_length` | float | 100 | 0..200 percent | Stripe Group |
| `stripe_softness` | float | 50 | 0..100 percent | Stripe Group |
| `chroma_fan_intensity` | float | 55 | 0..300 percent | Chroma Fan Group |
| `chroma_fan_radial_offset` | float | 25 | 0..200 percent | Chroma Fan Group |
| `chroma_fan_angle` | float | 0 | -360..360 degrees | Chroma Fan Group |
| `chroma_fan_scale` | float | 1 | 0.1..4 x | Chroma Fan Group |
| `chroma_fan_spread` | float | 55 | 0..100 percent | Chroma Fan Group |
| `chroma_fan_density` | float | 55 | 0..100 percent | Chroma Fan Group |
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

Eight presets: `start`, `quarter_spark`, `half_spiked`, `long_axes`, `polygon_ghosts`, `chroma_halo`, `subtle_star`, `full`.

## Fuel and performance

Single pass, no buffers/passes. At most two nearest base image taps (`source` + `to`, 8 channel reads). Spiked core, stripe and chroma fan are closed-form with fixed trig/exp work and no loops. Polygons is the only loop, bounded to 12 iterations and skipped when count is 0 or intensity is 0. Each polygon uses a few hash1 calls, atan2/hypot, trig and smoothstep; there is no noise/FBM in this plugin. Endpoints skip all work. Deterministic, non-temporal, comfortably inside 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_spiked' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_spiked' --out 'D:\fx\ninocut-fx-test\wave14\bcc_lens_flare_spiked\plugin.wasm' --no-package --json
```

MIT License.
