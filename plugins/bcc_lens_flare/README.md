# BCC Lens Flare

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flare` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Lens Flare** (BCC Lights), implemented only from the public control list in `research/parts/third_continuum.md`. No third-party code, binaries, flare preset files or element packs were used.

## Behavior

The official filter builds photo-realistic lens flares from 22 building-block element types (Caustic, Chroma Bands, Chroma Ring, Circle, Circles, Disc, Edge Streak, Ellipse, Fan Rays, Hot Spot, Polygon, Polygons, Radial Streaks, Random Spikes, Ring, Spikes, Spiral Rays, Star, Star Caustic, Stripe) and lists 110 documented controls across 9 groups. This clean-room standalone effect implements a procedural subset with 26 controls that covers the core Flare group plus representative Hot Spot, Stripe, Spikes, Chroma Ring, Ghost rows, Flicker and Noise behavior in one direct pixel shader. Output is premultiplied RGBA8 at source dimensions.

1. **Early-out.** `brightness <= 0` or `mix_with_original <= 0` copies the source.
2. **Coordinates.** Pixel offset from Position is divided by the short side, rotated by Angle, divided by Scale; horizontal coordinates are additionally divided by Aspect. Local rotated coordinates drive the spikes and ghost orientation.
3. **Hot Spot.** A tight Gaussian core plus a wide soft veil at `sigma = (1.0% + 11.5% * hot_spot_size/100) * (1 + 1.6*softness)` of the short side.
4. **Stripe.** A tapered anamorphic horizontal streak: Gaussian across Y times exponential falloff along Aspect-stretched X, length set by Stripe Length.
5. **Spikes.** Up to 12 full radial lines with hashed per-spoke length/brightness variation, Gaussian cross-section and `(1 - along/length)^1.6` falloff; accumulated energy is normalized by spike count.
6. **Chroma Ring / conic lines.** A soft ring at 0.34 local units plus near-origin radial conic lines; hue cycles around the ring with a radial twist. Chroma blends between the Flare Color and the full hue wheel.
7. **Ghosts.** Up to 8 elements along the line Position -> Pivot, using distance factors [0.55, 0.95, 1.35, 1.75, 2.15, 2.55, 2.95, 3.40] * Ghost Spacing. Types cycle through soft disc, hollow ring and hex-like polygon blob, with hashed size, brightness and hue.
8. **Flicker and Noise.** Flicker modulates all elements using a mix of sine and deterministic value noise on host time; Noise applies two octaves of screen-space value noise scaled by Noise Scale.
9. **Composite.** Flare light is normalized into a straight light layer with alpha = max channel, then composited with source-over using Add or Screen blend. Chroma/ghost colors use the hue palette, tinted elements use Color. Mix with Original blends back to the source.

### Clean-room approximations and limitations

- The official 110-control flare editor exposes per-element controls for 22 element types, element stack management, editable flare presets, an occlusion source/channel/threshold group and an edge flare group. This standalone plugin intentionally collapses those into representative global element controls: Hot Spot, Stripe, Spikes, Chroma Ring, ghosts, Flicker and Noise. The following documented elements/controls are **not** individually implemented: Caustic, Chroma Bands, Circle(s), Disc/Ellipse ramps, Edge Streak, Fan Rays, Random Spikes, Spiral Rays, Star Caustic, per-element angles/aspects/blur/color/position/noise variance, element Solo/Enable, occlusion source/invert/threshold, separate edge flare, and editable named flare presets.
- Defaults, ranges and formulas are not published by Boris FX. The analytic flare shapes, ghost placement factors, hue mapping, 26 controls, bounds and defaults are original clean-room choices based on the public conceptual descriptions.
- Noise is a screen-space multiplicative grain on the generated light, not a lens-space occlusion simulation. Ghost shapes are approximations (disc/ring/hex-like polygon) rather than a full bladed-aperture polygon model.
- GPU Rendering and shared host controls (Mocha/Pixel Chooser, Compare Mode, Preserve Alpha) are omitted.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `position` | vec2 | [0.72,0.3] |   | Flare | Origin of the lens flare (light source) in normalized image coordinates (0..1). |
| `pivot` | vec2 | [0.5,0.5] |   | Flare | End position of the flare axis. Ghosts are placed along the line from Position through Pivot and continue beyond it. |
| `blend` | enum | "Screen" |   | Flare | Blend mode for compositing the flare over the source. Screen retains highlights; Add clips more aggressively. |
| `color` | color | "#ffd9a0" |   | Flare | Base tint of the hot spot, streak and spikes; Chroma blends this color toward the full hue wheel for chroma/ghost elements. |
| `brightness` | float | 100 | 0..400 percent | Flare | Overall brightness multiplier of all flare elements; 0 copies the source. |
| `scale` | float | 1 | 0.1..4 x | Flare | Global size of the flare and its elements. |
| `aspect` | float | 1.25 | 0.25..4 x | Flare | Horizontal aspect ratio of the flare. Values above 1 elongate the hot spot, streak and rings horizontally. |
| `angle` | float | 0 | -180..180 degrees | Flare | Rotates the flare, including streak, spikes and ghost shapes, around Position. |
| `softness` | float | 35 | 0..100 percent | Flare | Blurs/softens all flare elements by widening hot spot, streak, spikes, ring, ghost edges and halo falloff. |
| `mix_with_original` | float | 100 | 0..100 percent | Flare | Shared Continuum blend back toward the untouched source (0 = original, 100 = fully filtered). |
| `hot_spot_size` | float | 35 | 0..100 percent | Flare Elements | Radius of the circular hot spot glow at the flare origin. |
| `hot_spot_brightness` | float | 120 | 0..300 percent | Flare Elements | Brightness of the hot spot core and its wide soft veil. |
| `streak_brightness` | float | 70 | 0..300 percent | Flare Elements | Brightness of the anamorphic tapered stripe running horizontally through the hot spot. |
| `streak_length` | float | 70 | 0..200 percent | Flare Elements | Length of the anamorphic stripe's exponential falloff. |
| `spikes_count` | int | 6 | 0..12  | Flare Elements | Number of full radial spike lines emanating from the hot spot (0 disables spikes). |
| `spikes_brightness` | float | 60 | 0..300 percent | Flare Elements | Brightness of the radial spikes. |
| `spikes_length` | float | 80 | 0..200 percent | Flare Elements | Length of the radial spikes. |
| `chroma_ring_brightness` | float | 45 | 0..300 percent | Flare Elements | Brightness of the rainbow chroma ring and the radial rainbow conic lines near the origin. |
| `chroma` | float | 55 | 0..100 percent | Flare Elements | Saturation of the chroma ring/ghost hue wheel and chromatic spread. 0 keeps the Flare Color tint; 100 uses full rainbow hues. |
| `ghosts_count` | int | 5 | 0..8  | Ghosts | Number of aperture ghosts along the Position-Pivot axis (0 disables ghosts). |
| `ghosts_brightness` | float | 55 | 0..300 percent | Ghosts | Brightness of the ghosts. Types cycle through soft discs, hollow rings and hex-like polygon blobs. |
| `ghost_spacing` | float | 1 | 0.25..2.5 x | Ghosts | Spreads or compresses ghost positions along the flare axis relative to the Pivot. |
| `flicker_amount` | float | 0 | 0..100 percent | Flicker | Amount of periodic exposure flickering applied to all flare elements; 0 disables flicker. |
| `flicker_speed` | float | 4 | 0..20  | Flicker | Speed of the flicker modulation in cycles per second relative to host time. |
| `noise_amount` | float | 0 | 0..100 percent | Noise | Amount of grain/breakup noise applied to all flare elements; 0 disables noise. |
| `noise_scale` | float | 6 | 1..20  | Noise | Size of the noise features. Larger values produce coarser, softer grain across the flare. |

## Inputs and output

- Implicit `source` RGBA8 premultiplied input only; no extra inputs are declared.
- Output `rgba8`, dimensions `same` as source. Flare light adds alpha on transparent pixels; RGB is premultiplied and clamped to output alpha. Add and Screen are supported.

## Presets

- `warm_anamorphic`: Warm horizontal anamorphic streak with light ghost trails and subtle flicker.
- `six_point_star`: Cool six-point star burst with a compact bright core and Add blend.
- `cool_ghost_chain`: Cool blue flare with a long chain of rainbow ghost discs and rings.
- `prism_ring`: Rainbow diffraction ring and conic lines with eight slender spikes.
- `sparkling_noise`: Energetic star with visible grain breakup, flicker and warm gold core.
- `subtle_glint`: Low-strength Screen glint with small core and minimal ghosting.

## Fuel and performance

Single pass, no named passes, buffers or state. Per active pixel: bounded loops of at most 12 spikes and at most 8 ghosts (24 and 16 trig/hash evaluations respectively), plus constant analytical hot spot, streak, chroma ring, flicker and optional 2-noise evaluation. Total loop iterations are capped at 20. Work is skipped entirely when Brightness or Mix is zero; ghost loops are skipped when ghost count or brightness is zero, spike loops when spike count or brightness is zero. No FBM, recursion, or unbounded loops.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare' --out 'D:\fx\ninocut-fx-test\wave12\bcc_lens_flare\plugin.wasm' --no-package --json
```

MIT License.
