# BCC Lens Flare Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_flare_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Flare Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Clean-room two-input transition in which an evolving lens flare conceals an underlying dissolve between outgoing source and incoming `to`. The flare marches along a Light Source -> Pivot axis and can combine a core/ring, flicker, shimmer, analytic rays, direct-noise fog, bounded ghost elements, an anamorphic stripe and color peaks. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns nearest `to`, before envelope, flare or loop work.
2. **Envelope & dissolve.** `Flare Ease In/Mid/Out` shape a bell-hump flare envelope `pow(4u(1-u), 1+EaseMid)` that peaks mid-transition. Underlying dissolve uses `D = clamp(0.5 + (t-0.5)/max(dissolve_duration/100,0.0001), 0, 1)`.
3. **Axis.** `light_source` and `pivot` are normalized points converted to pixels; axis `A = Pivot - LightSource`. Flare center is `LightSource + A * flare_position/100` (100 = at Pivot). Ghost positions and ray/stripe positions are offsets along the same pixel axis relative to the flare center.
4. **Flicker & shimmer.** Smooth flicker sums two sines; Sharp flicker switches between +/-1 using a deterministic hashed step of `time * speed`; `flicker_amount` scales brightness modulation. Shimmer smoothly modulates ray length with `time * shimmer_speed` and transition phase.
5. **Flare Group.** Two Gaussian core terms (broad halo 0.82x and hot core 0.24x of `flare_scale * 0.065 * min(w,h)`) add `flare_color * flare_intensity * flare_envelope`. Optional ring is a Gaussian around `ring_radius/100 * 0.5 * min(w,h)` with ring color/intensity.
6. **Rays Group.** Analytic angular lobes `abs(cos(angle*N/2))^(1/width)` multiplied by radial falloff (`Straight` decays fastest with narrow falloff, `Taper` widens, `Bright Taper` adds a brightening ramp). `rays_shape` selects Star, Burst (phase-warped lobes), Cross (adds cardinal bars) or Anamorphic (adds a rotated horizontal bar). Each lobe gets deterministic hashed length variance from `rays_scale_variance` and `rays_seed`; optional Sub Beam multiplies a second cosine comb; `rays_rotation` rotates the analytic frame; `rays_position` offsets origin along the axis.
7. **Fog Group.** Rotated anisotropic coordinates centered on the flare; `exp(-r^2*0.9)` envelope times `(0.35 + 1.15*fbm2(...3 octaves))`, colored by Fog Color mixed toward Flare Color.
8. **Ghost groups.** `polygons_on`, `discs_on`, `hollows_on` run bounded loops (counts clamped 0..12). Each ghost center starts at `flare_center + A*(position/100 + k*spread/100*factor)`. Polygons use regular pentagon/hexagon radial boundary with soft filled interior and brighter rim; discs are soft filled circles; hollows are Gaussian rings. Per-ghost hashes from `element_seed` scale size, intensity and color (mixed toward Flare Color) weighted by `element_variance`.
9. **Stripe Group.** Rotated bar through the flare origin: Gaussian falloff along its length and exponential cross-section; `stripe_position` shifts along the axis and `stripe_softness` widens the cross-section.
10. **Color/blend.** Underlying dissolve is graded by Brightness/Contrast/Saturation Peak gains interpolated from neutral by the flare envelope. Accumulated light blends with Add or Screen (`1-(1-base)(1-light)`) and adds matching alpha. `mix_with_original` blends final result toward the plain pre-grade dissolve.

### Clean-room approximations and limitations

- The official BCC Lens Flare Dissolve page lists 257 controls across 21 groups with no defaults, ranges, formulas or presets. A one-pass real-time plugin cannot reproduce all optical elements 1:1. This clean-room version selects 79 representative controls: core/ring Flare, Light Flicker, Auto-Shimmer, analytic Rays, Fog, Polygons, Discs, Hollows, Stripe, Color peaks and Animation Tuning.
- `element_variance` and `element_seed` (group Element Variation) are clean-room consolidated stand-ins for the many per-group scale/intensity/color variance and seed sliders; `blend` (Add/Screen) is a clean-room convenience based on the BCC+ flare family. `light_source`, `pivot`, axis placement and all defaults/ranges are original clean-room choices.
- Rays are analytic cosine lobes rather than pre-rendered textures; Shapes Star/Burst/Cross/Anamorphic and types Straight/Taper/Bright Taper are clean-room formulas, and `rays_shape` Anamorphic intentionally adds an extra rotated bar plus partial stellar rays. Ghosts are flat 2D shapes with hash variation, not 3D-projected lens elements. Fog is 3-octave direct FBM with an anisotropic envelope, not volumetric scattering. Stripe is a Gaussian bar, not a diffraction profile.
- Omitted documented controls include texture/orbs on lens, elliptic/star caustics, chroma hoops/fans, chromatic aberration, trigger edge/center zones, detailed ray interval/radial/color variance and sub-element seed controls, faded ring, polygon shape beyond pentagon/hexagon, Render/HUD controls (`View Ease Curve`) and shared host controls.
- `Mix With Original` returns the plain underlying dissolve before grading/flare, not raw source. Flare shape defaults (`light_source` [0.3,0.35], Pivot [0.5,0.5], rings off, ghosts off, fog/stripe off, etc.) are clean-room.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `light_source` | vec2 | [0.3, 0.35] | XY vector | Flare Group | Normalized XY position of the light source point. |
| `pivot` | vec2 | [0.5, 0.5] | XY vector | Flare Group | Normalized pivot XY that defines the flare axis and ghost spacing. |
| `flare_on` | bool | true | true / false | Flare Group | Renders the central flare glow. |
| `flare_color` | color | #fff2d0 | color | Flare Group | Color of the main flare and default axis tint. |
| `flare_intensity` | float | 100 | 0..400 percent | Flare Group | Brightness of the central flare. |
| `flare_scale` | float | 1 | 0.1..4 x | Flare Group | Overall size of the flare core and derived elements. |
| `flare_position` | float | 100 | -200..200 percent | Flare Group | Position of the flare along the axis from Light Source to Pivot; 100 places it at Pivot. |
| `blend` | enum | Add | Add / Screen | Flare Group | How flare light is blended over the transition. |
| `draw_ring` | bool | false | true / false | Flare Group | Draws a colored soft ring around the flare. |
| `ring_color` | color | #7fc8ff | color | Flare Group | Color of the flare ring. |
| `ring_intensity` | float | 60 | 0..400 percent | Flare Group | Brightness of the flare ring. |
| `ring_radius` | float | 35 | 0..200 percent | Flare Group | Radius of the ring as a percentage of half the shorter frame side. |
| `flicker_type` | enum | Smooth | Smooth / Sharp | Light Flicker Group | Smooth flowing or sharp staccato deterministic light flicker. |
| `flicker_speed` | float | 2 | 0..20 x | Light Flicker Group | Speed of the automatic light flicker. |
| `flicker_amount` | float | 15 | 0..100 percent | Light Flicker Group | Amount by which flare brightness flickers. |
| `shimmer_speed` | float | 2 | 0..20 x | Auo-Shimmer Group | Speed of the automatic ray shimmer. |
| `shimmer_amount` | float | 20 | 0..100 percent | Auo-Shimmer Group | Amount by which the ray lengths shimmer during the transition. |
| `rays_on` | bool | true | true / false | Rays Group | Enables the starburst rays element. |
| `rays_shape` | enum | Star | Star / Burst / Cross / Anamorphic | Rays Group | Overall ray layout preset. |
| `rays_color` | color | #ffe0a8 | color | Rays Group | Color of the rays. |
| `rays_mix_with_flare` | float | 50 | 0..100 percent | Rays Group | Blends the ray color toward the main Flare Color. |
| `rays_intensity` | float | 80 | 0..400 percent | Rays Group | Brightness of the rays. |
| `rays_scale` | float | 1 | 0.1..4 x | Rays Group | Length of the rays. |
| `rays_position` | float | 0 | -100..100 percent | Rays Group | Offsets the ray origin along the Light Source to Pivot axis. |
| `rays_rotation` | float | 0 | -180..180 degrees | Rays Group | Rotates the ray pattern. |
| `rays_type` | enum | Straight | Straight / Taper / Bright Taper | Rays Group | Radial falloff of the rays: thin fading straight rays, widening taper, or increasingly bright taper. |
| `rays_width` | float | 1 | 0.2..8 x | Rays Group | Width of the individual rays. |
| `rays_count` | int | 12 | 3..32 | Rays Group | Number of ray lobes. |
| `sub_beam_on` | bool | false | true / false | Rays Group | Splits each ray into smaller sub-beams. |
| `sub_beam_count` | int | 3 | 2..8 | Rays Group | Number of sub-beams per ray. |
| `rays_scale_variance` | float | 40 | 0..100 percent | Rays Group | Varies ray length deterministically between neighboring lobes. |
| `rays_seed` | float | 0 | 0..9999 | Rays Group | Seed for ray scale variance. |
| `fog_on` | bool | false | true / false | Fog Group | Composites procedural fog around the flare. |
| `fog_intensity` | float | 35 | 0..200 percent | Fog Group | Opacity of the flare fog. |
| `fog_color` | color | #ffffff | color | Fog Group | Color of the flare fog. |
| `fog_mix_with_flare` | float | 50 | 0..100 percent | Fog Group | Blends the fog color with the main Flare Color. |
| `fog_scale` | float | 1 | 0.2..4 x | Fog Group | Size of the fog bank. |
| `fog_rotation` | float | 0 | -180..180 degrees | Fog Group | Rotates the anisotropic fog bank. |
| `polygons_on` | bool | false | true / false | Polygons Group | Renders colored polygonal ghost elements along the flare axis. |
| `polygon_color` | color | #ffb86b | color | Polygons Group | Color of the polygon ghosts. |
| `polygon_intensity` | float | 50 | 0..200 percent | Polygons Group | Opacity of the polygons. |
| `polygon_scale` | float | 1 | 0.1..4 x | Polygons Group | Size of the polygons. |
| `polygon_position` | float | 50 | -200..200 percent | Polygons Group | Position of the first polygon along the flare axis. |
| `polygon_rotation` | float | 0 | -180..180 degrees | Polygons Group | Rotation of the polygons. |
| `polygon_count` | int | 3 | 0..12 | Polygons Group | Number of polygon ghosts. |
| `polygon_shape` | enum | Hexagon | Pentagon / Hexagon | Polygons Group | Number of sides of the polygon ghosts. |
| `polygon_spread` | float | 20 | 0..100 percent | Polygons Group | Spacing between polygon ghosts along the axis. |
| `discs_on` | bool | false | true / false | Discs Group | Renders colored disc ghosts along the flare axis. |
| `disc_color` | color | #8ecbff | color | Discs Group | Color of the disc ghosts. |
| `discs_intensity` | float | 45 | 0..200 percent | Discs Group | Opacity of the discs. |
| `discs_scale` | float | 1 | 0.1..4 x | Discs Group | Size of the discs. |
| `discs_position` | float | 40 | -200..200 percent | Discs Group | Position of the first disc along the flare axis. |
| `discs_count` | int | 4 | 0..12 | Discs Group | Number of disc ghosts. |
| `discs_spread` | float | 16 | 0..100 percent | Discs Group | Spacing between discs along the axis. |
| `hollows_on` | bool | false | true / false | Hollows Group | Renders colored hollow ring ghosts along the flare axis. |
| `hollow_color` | color | #ffd7f0 | color | Hollows Group | Color of the hollow rings. |
| `hollows_intensity` | float | 40 | 0..200 percent | Hollows Group | Opacity of the hollows. |
| `hollows_scale` | float | 1 | 0.1..4 x | Hollows Group | Size of the hollow rings. |
| `hollows_position` | float | 30 | -200..200 percent | Hollows Group | Position of the first hollow along the flare axis. |
| `hollows_count` | int | 3 | 0..12 | Hollows Group | Number of hollow rings. |
| `hollows_spread` | float | 15 | 0..100 percent | Hollows Group | Spacing between hollow rings along the axis. |
| `element_variance` | float | 35 | 0..100 percent | Element Variation | Consolidated clean-room size, intensity and color variation applied to polygon, disc and hollow ghosts. |
| `element_seed` | float | 7 | 0..9999 | Element Variation | Deterministic seed for ghost variation and the axis ghost order. |
| `stripe_on` | bool | false | true / false | Stripe Group | Renders an anamorphic horizontal light stripe through the flare. |
| `stripe_color` | color | #ffd9a0 | color | Stripe Group | Color of the stripe. |
| `stripe_intensity` | float | 45 | 0..200 percent | Stripe Group | Brightness of the stripe. |
| `stripe_length` | float | 75 | 0..200 percent | Stripe Group | Length of the stripe. |
| `stripe_position` | float | 0 | -100..100 percent | Stripe Group | Offsets the stripe along the flare axis. |
| `stripe_angle` | float | 0 | -180..180 degrees | Stripe Group | Angle of the stripe; 0 is horizontal. |
| `stripe_softness` | float | 35 | 0..100 percent | Stripe Group | Softness of the stripe cross-section. |
| `brightness_peak` | float | 110 | 0..200 percent | Color Group | Maximum brightness applied to the underlying dissolve at the flare peak. |
| `contrast_peak` | float | 110 | 0..200 percent | Color Group | Maximum contrast applied to the underlying dissolve at the flare peak. |
| `saturation_peak` | float | 105 | 0..200 percent | Color Group | Maximum saturation applied to the underlying dissolve at the flare peak. |
| `mix_with_original` | float | 0 | 0..100 percent | Color Group | Blends the graded and flared result with the plain unfiltered dissolve. |
| `flare_ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the flare envelope ramps in. |
| `flare_ease_mid` | float | 0 | 0..100 percent | The Animation Tuning Group | Shapes the rate of change in the middle of the transition. |
| `flare_ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the flare envelope settles out. |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group | Timing window of the underlying dissolve relative to the flare animation. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), declared in `effect.inputs` with role `image`.
- Output `rgba8`, dimensions `same` as source; premultiplied RGBA with RGB clamped to output alpha. Nearest sampling (`filter 0`, clamp wrap).
- Exact 0/1 handling: `completion <= 0` copies source; `completion >= 100` returns nearest `to`.

## Presets

Seven presets (`classic_warm`, `anamorphic_blue`, `ghost_hexagons`, `fog_burst`, `hollow_orbit`, `full_flare_mix`, `full`) cover warm ring/star, blue anamorphic streak, axis ghosts, fog burst, hollow orbit, a full multi-element showcase and exact 100%.

| Preset | Description | Overrides |
| --- | --- | --- |
| `classic_warm` | Warm central star flare with a ring over a full dissolve. | `completion`=50, `flare_color`=#fff2d0, `flare_intensity`=110, `rays_intensity`=90, `rays_count`=14, `draw_ring`=true, `ring_color`=#7fc8ff, `ring_intensity`=45, `rays_shape`=Star, `flicker_amount`=12, `shimmer_amount`=20 |
| `anamorphic_blue` | Cool horizontal streak and low rays for a widescreen flash. | `completion`=50, `flare_color`=#d8efff, `rays_color`=#8fc8ff, `rays_shape`=Anamorphic, `rays_type`=Straight, `rays_intensity`=55, `rays_width`=1.6, `stripe_on`=true, `stripe_color`=#9fd8ff, `stripe_intensity`=120, `stripe_length`=150, `stripe_softness`=30, `flare_intensity`=125, `blend`=Screen, `saturation_peak`=115 |
| `ghost_hexagons` | Hexagon polygons and discs strung along the light axis. | `completion`=50, `polygons_on`=true, `polygon_color`=#ffb86b, `polygon_intensity`=70, `polygon_count`=4, `polygon_spread`=22, `discs_on`=true, `disc_color`=#8ecbff, `discs_intensity`=50, `discs_count`=4, `element_variance`=45, `rays_intensity`=65, `draw_ring`=true, `ring_intensity`=35 |
| `fog_burst` | Soft fog bank, bright tapered rays and a tight core. | `completion`=50, `fog_on`=true, `fog_intensity`=45, `fog_color`=#fff0d8, `fog_scale`=1.3, `rays_type`=Bright Taper, `rays_scale`=1.35, `rays_count`=18, `rays_intensity`=100, `flare_scale`=1.15, `flare_ease_mid`=20, `dissolve_duration`=85 |
| `hollow_orbit` | Hollow rings, subtle discs and a striped warm glint. | `completion`=50, `hollows_on`=true, `hollow_color`=#ffd7f0, `hollows_intensity`=65, `hollows_count`=4, `discs_on`=true, `discs_intensity`=35, `discs_count`=3, `stripe_on`=true, `stripe_intensity`=40, `polygons_on`=false, `rays_intensity`=55, `draw_ring`=false, `element_seed`=19 |
| `full_flare_mix` | Dense showcase with rays, fog, polygons, discs, hollows and a stripe. | `completion`=45, `flare_intensity`=130, `flare_scale`=1.1, `draw_ring`=true, `ring_intensity`=55, `rays_on`=true, `rays_shape`=Burst, `rays_type`=Taper, `rays_count`=20, `rays_intensity`=90, `fog_on`=true, `fog_intensity`=25, `polygons_on`=true, `polygon_intensity`=55, `polygon_count`=3, `discs_on`=true, `discs_intensity`=45, `discs_count`=4, `hollows_on`=true, `hollows_intensity`=40, `hollows_count`=3, `stripe_on`=true, `stripe_intensity`=35, `flare_ease_in`=15, `flare_ease_out`=25, `dissolve_duration`=90, `brightness_peak`=120, `contrast_peak`=115, `saturation_peak`=110 |
| `full` | Fully on to image. | `completion`=100 |

## Fuel and performance

Single pass, no render buffers, no texture taps beyond the local source/`to` pixels (implicit source read + 1 nearest `to` read per channel in the active path). Work is dominated by trigonometry and up to 3 bounded loops: Polygons, Discs and Hollows each clamp count to 12 -> at most 36 ghost evaluations per pixel; each enabled group is additionally gated by its toggle, count > 0 and intensity > 0. Fog adds one 3-octave `fbm2` when enabled. No loops run for disabled/zero-count groups and endpoints skip everything. Heavy all-groups presets are still bounded and deterministic.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_flare_dissolve' --out 'D:\fx\ninocut-fx-test\wave9\bcc_lens_flare_dissolve\plugin.wasm' --no-package --json
```

MIT License.
