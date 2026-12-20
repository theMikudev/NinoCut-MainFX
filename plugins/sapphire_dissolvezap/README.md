# DissolveZap

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_dissolvezap` (clean-room remake of Boris FX Sapphire 2027 **DissolveZap**, `S_DissolveZap`, category Dissolve Transitions). Output is `rgba8`, same dimensions. Source is the foreground/first clip; the required input **`to`** is the background/second clip (`--effect-input to=shot2.png`).

## Behavior

Sapphire describes DissolveZap as a two-clip dissolve with animated lightning bolts: the clips dissolve into one another as the lightning expands.

- **Progress** runs **0..1** (Sapphire's documented *Dissolve Percent* range). **Dissolve Off to Bg** (default) shows source at 0 and `to` at 1; **Dissolve On from Bg** reverses the timeline. **Auto Trans** uses `frame/(duration_frames-1)`.
- **Exact effective progress 0 or 1 early-outs** to raw source or raw `to` (no lightning, no bloom, no alpha modification).
- **Dissolve Speed** (default 5, 1..10) compresses only the clip cross-fade around the midpoint: `d = clamp((q - 0.5)*speed + 0.5, 0, 1)`. Speed 1 dissolves across the full duration; speed 5 completes the cross-fade between q = 0.4 and 0.6 while the lightning still builds and recedes over the whole transition, giving a snappier, flash-like cut at speed 10.
- **Lightning storm**: `env = sin(pi*q)` sets storm size/brightness, peaking at q = 0.5. Bolt `i` of `Max Bolts` becomes visible as `smoothstep(thr - 0.12, thr + 0.12, env)` with `thr = (i + 0.5)/Max Bolts`, so the storm starts with a few bolts, reaches Max Bolts at the midpoint and recedes. Bolt brightness weight is `vis * (0.35 + 0.65*env)`.
- **Geometry** is built once per frame into a bounded 116-segment buffer table at pixel (0,0) by a geometry pass:
  - Each bolt starts at **Start** (offset from frame centre in units of `0.5*min(W,H)`) and ends at **End** plus a seeded random disk offset of radius **Vary Endpoint** (uniform by `sqrt(hash)`). The endpoint angle drifts slowly with `frame` and jitters slightly per frame, so bolts animate.
  - A **3-segment jagged path** follows the sampled sub-range `[Start Offset, Start Offset + Length]` (clamped 0..1): `P(u) = A + (B-A)*u + perp*(j1*sin(pi*u) + j2*sin(2*pi*u))`, with seeded bend amplitudes and per-frame flicker bounded by 22% of bolt length and 20% of half-min frame.
  - **Branchiness** (0..20) is the probability `Branchiness/20` that a bolt grows one extra branch segment from the middle of its drawn range, angled +/- (0.35..0.85) rad off the main direction. With the 40-bolt clean-room cap, main segments use 120 of 128 slots, so high branchiness fills the remaining slots first-come; lower bolt counts leave room for every bolt to branch.
- **Core and bolt glow**: for each active segment the shader computes nearest-point distance `d` to the capsule. Core intensity = `clamp(hw + 0.75 - d, 0, 1) * iw` where `hw = Bolt Width * 0.10 * 0.5*min(W,H) * segment width variation`; glow = `clamp(1 - d / (hw + Zap Glow Width*0.25*min(W,H)), 0, 1)^2 * iw`. Both take the maximum across segments, preventing additive blow-out near the origin.
- **Colors/brightness**: core light = `core * Zap Bright * Zap Color`; bolt glow = `glow * Zap Glow Bright * Zap Glow Color`; both multiply the storm envelope `0.35 + 0.65*env`.
- **Background glow**: a 5-tap cross at radius `Bg Glow Width * 0.5 * min(W,H)` samples the dissolving clips, unpremultiplies each tap, and weights straight RGB by `luma^2`. Taps are weighted 1 (centre) and 0.5 (4 neighbours), normalised by 3, then scaled by `Bg Glow Bright * env * 0.25 * Bg Glow Color`. With Bg Glow Width 0 the centre tap still enhances bright areas; Bg Glow Bright 0 disables the pass.
- **Output alpha**: `a = clamp(baseA + Affect Alpha * clamp(max(additive light RGB), 0, 1) * (1 - baseA), 0, 1)`. RGB is `clamp(baseRGB + additive light, 0, 1)`.

## Parameters

| Name | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| progress | float | 0 | 0..1 | Transition | Transition progress 0..1 (Sapphire documents Dissolve Percent 0..1). 0 = raw source, 1 = raw to; intermediate values drive both the dissolve and the expanding lightning storm. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | "Dissolve Off to Bg", "Dissolve On from Bg" | Transition | Dissolve Off to Bg transitions from source (foreground) to to (background); Dissolve On from Bg reverses direction. |
| auto_trans | bool | false | bool | Transition | Off: drive the transition with Progress. On: ramp automatically using frame/(duration_frames-1). |
| dissolve_speed | float | 5 | 1..10 | Dissolve | Compresses the clip cross-fade around mid-transition: ratio = clamp((progress - 0.5)*speed + 0.5, 0, 1). 1 dissolves over the full duration; higher values snap faster while bolts still build and fade over the whole transition. Docs default 5, range 1 or greater; NinoCut cap 10. |
| max_bolts | int | 35 | 1..40 | Bolts | Maximum number of lightning bolts at the midpoint of the transition (storm visibility peaks at progress 0.5). Docs default 35, range 1..500; clean-room cap 40 to keep the bounded segment table and per-pixel fuel compact. |
| start | vec2 | [0,0] | x, y (clamped in shader) | Bolts | Bolt origin offset from frame centre in units of 0.5*min(W,H); [0,0] is frame centre. Components clamped -8..8 in the shader. |
| end | vec2 | [0,0] | x, y (clamped in shader) | Bolts | Base endpoint offset from frame centre in units of 0.5*min(W,H); [0,0] is frame centre. Vary Endpoint scatters each bolt's actual endpoint around this point. |
| vary_endpoint | float | 1.4 | 0..8 | Bolts | Radius (in units of 0.5*min(W,H)) of the random disk around End in which each bolt's endpoint is scattered. Default 1.4; 0 makes every bolt end at End. |
| bolt_width | float | 0.112 | 0.001..2 | Bolts | Lightning core thickness. Clean-room scale: core half-width = Bolt Width * 0.10 * 0.5*min(W,H) pixels (about 6 px radius at 1080p with the 0.112 default). Docs default 0.112, range 0 or greater; cap 2. |
| branchiness | float | 5 | 0..20 | Bolts | Scales how many bolts grow an extra branch segment: branch probability = Branchiness / 20 per bolt (default 5 = about 25% of bolts, 20 = every bolt). Clean-room cap one branch per bolt. Docs range 0..20. |
| zap_bright | float | 1 | 0..16 | Lightning Color | Scales the brightness of the lightning core. Docs default 1, range 0 or greater; clean-room cap 16. |
| zap_color | color | "#ffffff" | color | Lightning Color | RGB color multiplier of the lightning core (documented default [1,1,1] white). |
| zap_glow_bright | float | 2 | 0..16 | Lightning Color | Scales the brightness of the soft glow around the bolts. Docs default 2, range 0 or greater; clean-room cap 16. |
| zap_glow_color | color | "#8080ff" | color | Lightning Color | RGB color of the lightning glow (documented default rgb [0.5,0.5,1], blue-violet). |
| zap_glow_width | float | 0.224 | 0..4 | Lightning Color | Radius of the soft falloff around each bolt: glow radius = Bolt half-width + Zap Glow Width * 0.25 * min(W,H) pixels. Docs default 0.224, range 0 or greater; cap 4. |
| bg_glow_bright | float | 8 | 0..32 | Background Glow | Scales the input-derived background bloom at the midpoint of the transition (peaks with sin(pi*progress)). 0 disables the background glow. Docs default 8, range 0 or greater; cap 32. |
| bg_glow_color | color | "#ffffff" | color | Background Glow | RGB color multiplier of the background glow (documented default [1,1,1] white). The glow energy itself comes from the bright areas of the dissolving clips. |
| bg_glow_width | float | 0.4 | 0..4 | Background Glow | Radius of the 5-tap cross background bloom: tap offset = Bg Glow Width * 0.5 * min(W,H) pixels. A zero width still enhances bright areas via the centre tap. Docs default 0.4; cap 4. |
| start_offset | float | 0 | 0..1 | Draw Range | Offset along each full start-to-end bolt path where drawing begins (0 = at Start, 1 = at End). Useful for animating a strike. Docs range 0 or greater; clean-room cap 1. |
| length | float | 1 | 0..1 | Draw Range | Fraction of the bolt path drawn from Start Offset toward End. 1 draws to the end; less than 1 leaves a partial strike. Clean-room cap 1; 0 disables bolt geometry. |
| rand_seed | int | 0 | 0..10000 | Random | Deterministic seed for bolt endpoints, bends, branch placement and per-frame flicker. Same seed and frame give repeatable bolts. Docs default 0, range 0 or greater; clean-room cap 10000. |
| affect_alpha | float | 1 | 0..4 | Output | Adds opacity from the lightning, glow and background bloom to output alpha: a = baseA + Affect Alpha * clamp(max(R,G,B) of additive light, 0, 1) * (1 - baseA). 0 leaves alpha as the dissolved clips only. Docs default 1, range 0 or greater; cap 4. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Second/background clip that dissolves in under the lightning storm. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: exact source output (Off to Bg), no lightning. |
| quarter_build | 25%: storm building, partial dissolve with default Dissolve Speed 5. |
| half_defaults | 50%: peak storm with documented defaults (35 bolts, Dissolve Speed 5, blue-violet glow). |
| half_slow_dissolve | 50% peak storm with Dissolve Speed 1 so the clips dissolve across the whole transition. |
| half_dense_branches | 50% with the 40-bolt clean-room cap and heavy branching (Branchiness 12). |
| half_thick_bolts | 50% with thicker 0.18 bolts and wider 0.5 lightning glow. |
| half_violet_storm | 50% with a violet core glow and warm amber input bloom. |
| half_partial_strike | 50% with Start Offset 0.2 and Length 0.55 for a partial lightning strike. |
| reverse_quarter | Reverse direction (Dissolve On from Bg) at 25% progress. |
| three_quarter | 75%: storm receding with defaults. |
| full | 100%: exact to output (Off to Bg), no lightning. |

## Clean-room approximations, caps and fuel

- **Bolt geometry** is a clean-room 3-segment sinusoidal-bend path plus at most one branch segment per bolt (max 116 segments). Sapphire's proprietary multi-octave bolt generator, exact branch tree and dissolve mask shape are unpublished; here the clips cross-fade uniformly while the storm expands over them.
- **Bounded caps**: Max Bolts 1..40 (docs default 35, range up to 500), segment table 128, Start/End offsets +/-8 half-min units, Vary Endpoint 0..8, Bolt Width 0.001..2, Branchiness 0..20, brightness caps 16 (Zap/Zap Glow) and 32 (Bg Glow), glow/bg widths 0..4, Start Offset and Length 0..1, Rand Seed 0..10000, Affect Alpha 0..4. Segment width, endpoint rotation speed, jitter amplitudes and glow scale (`0.10`/0.25/0.5) are clean-room choices.
- **Fuel profile**: two pipeline stages. `zp_geom` writes up to 116 segments only at pixel (0,0) (loop over Max Bolts with O(1) work per bolt). The final shader loops over at most 128 active segments (typically 105 + branches for defaults; fewer at the storm edges because invisible bolts emit no segments), each iteration a capsule distance and quadratic glow with no input samples. The optional background bloom adds a fixed 5-tap loop (up to 10 nearest channel lookups per channel group) only when Bg Glow Bright > 0 and q in (0,1). If fuel is tight on large frames, lower Max Bolts, Branchiness, or set Bg Glow Bright to 0.
- No multipass blur buffers, no state, no motion blur, no adaptive filtering. On-screen widget toggles (Show Start / Show Vary Endpoint), shared Mocha mask/tracking, OCIO and Load/Save Preset framework controls are not implemented. All sampling/geometry is deterministic and seeded by Rand Seed + frame.
- Preset values include every parameter so presets are self-contained.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

- Fuel note: segment table capped at 116 segments (was 128) so `half_dense_branches` passes the 64x64 SDK 1.8.0 budget; verified default + all presets pass at 64x64 on CLI 1.8.0.
