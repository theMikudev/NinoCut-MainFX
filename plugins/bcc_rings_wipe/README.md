# BCC Rings Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rings_wipe` — a clean-room remake of the Boris FX Continuum 2027 **BCC Rings Wipe** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-rings-wipe.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input radial transition made of separate concentric ring bands that either expand outward from Center or sweep inward from the frame edges. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** Completion (or Auto progress) at 0/100 returns layers through early-outs before easing, masks, shadow or sampling work. With Reverse Transition the roles are swapped (0 shows `to`, 100 shows source).
2. **Animation & ease.** Animation=Percent Done uses `completion`; Auto uses `frame / (duration_frames - 1)` (0 on a single frame). Ease In/Out blend progress with `p^2` and `1-(1-p)^2`.
3. **Ring geometry.** Pixel distance from Center is rotated by Stretch Angle, scaled by 1/Stretch along the rotated U axis and normalized by the farthest frame corner. `ring_count` (1..24) splits that radius into bands; `ring_offset` shifts band boundaries by a fraction of one period. Each band has a staggered local reveal threshold, yielding independent ring bands that fill as progress advances. Invert Wipe uses `1 - radius`, so bands sweep from the outer edges toward Center.
4. **Softness.** Ring edges use `smoothstep(t0, t1, band_fraction)` with band softness derived from Softness (0 gives crisp rings).
5. **Gradient Group.** When Gradient On, a linear ramp along Gradient Angle offsets ring thresholds by Gradient Amount, making one side of the frame lead the other.
6. **Drop Shadow Group.** When Drop Shadow On, the ring mask is evaluated again at the pixel shifted opposite Shadow Direction by Distance; where the shifted mask is still covered by the outgoing layer and the current pixel is revealed, the incoming layer is darkened toward Color by Strength. Shadow Softness widens the shifted mask edge. Intended for opaque clips, as documented.
7. **Composite.** Output is `mix(source, to_with_shadow, ring_mask)`; RGB is clamped to output alpha.

### Clean-room approximations and limitations

- Official documentation gives no defaults, ranges or formulas. All defaults, bounds and the specific ring-band stagger, smoothstep mapping and gradient coupling are clean-room choices.
- The HUD-only `View Ease Curve` control is omitted.
- Ring bands are a direct procedural mask (no textures); Stretch is applied as an axis scale rather than a true aspect resize.
- Auto animation follows the NinoCut sequence length (duration x fps) instead of host transition handles.
- Continuum shared host controls (Mocha, Pixel Chooser, Compare Mode, GPU Rendering) are omitted.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition | Transition completion. |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition | Manual vs sequence-driven progress. |
| `reverse_transition` | bool | false | bool | Transition | Swap layers and reverse progress. |
| `invert_wipe` | bool | false | bool | Transition | Rings move inward from edges. |
| `center` | vec2 | [0.5, 0.5] | normalized XY | Transition | Ring center. |
| `ring_count` | int | 6 | 1..24 | Transition | Number of ring bands. |
| `ring_offset` | float | 0 | -100..100 percent | Transition | Shifts band boundaries. |
| `softness` | float | 15 | 0..100 percent | Transition | Ring edge softness. |
| `stretch` | float | 1 | 0.25..4 x | Transition | Ring aspect stretch. |
| `stretch_angle` | float | 0 | -360..360 degrees | Transition | Stretch axis rotation. |
| `gradient_on` | bool | false | bool | The Gradient Group | Enable linear gradient modulation. |
| `gradient_amount` | float | 45 | 0..100 percent | The Gradient Group | Gradient modulation strength. |
| `gradient_angle` | float | 45 | -360..360 degrees | The Gradient Group | Gradient direction. |
| `drop_shadow_on` | bool | false | bool | The Drop Shadow Group | Enable drop shadow. |
| `shadow_color` | color | #000000 | color | The Drop Shadow Group | Shadow color. |
| `shadow_strength` | float | 70 | 0..100 percent | The Drop Shadow Group | Shadow opacity. |
| `shadow_direction` | float | 135 | -360..360 degrees | The Drop Shadow Group | Shadow offset angle. |
| `shadow_distance` | float | 18 | 0..300 pixels | The Drop Shadow Group | Shadow offset distance. |
| `shadow_softness` | float | 30 | 0..100 percent | The Drop Shadow Group | Shadow edge softness. |
| `ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | Slow-in amount. |
| `ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | Slow-out amount. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), role `image`.
- Output `rgba8`, dimensions `same` as source; nearest sampling (filter 0, clamp wrap).
- Exact 0/100 handling via early-outs as described above.

## Presets

Eight presets: `start`, `quarter_rings`, `half_soft`, `dense_rings`, `inward_half`, `gradient_half`, `shadowed_half`, `full`. They cover endpoints, quarter, default half, dense crisp rings, inward sweep, gradient skew, shadowed rings and exact full.

## Fuel and performance

Single pass, no buffers/passes/textures beyond the implicit source pixel and one nearest `to` tap. The ring mask is closed-form (clamp, floor, hypot, smoothstep, sin/cos); the optional drop shadow re-evaluates the same closed-form mask once at an offset pixel (no image taps). Work is constant per active pixel with no loops; endpoints skip all work. Deterministic, non-temporal, and comfortably inside the host fuel budget of 200M base + 1024 per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rings_wipe' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rings_wipe' --out 'D:\fx\ninocut-fx-test\wave14\bcc_rings_wipe\plugin.wasm' --no-package --json
```

MIT License.
