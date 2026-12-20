# ZapFrom

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_zapfrom` (clean-room remake of Boris FX Sapphire 2027 **ZapFrom**, `S_ZapFrom`, category Lightning Zaps). Output is `rgba8`, same dimensions. The main source clip is the **background**. Two optional inputs: **`from_object`** (edges of objects in this clip emit the lightning; falls back to the source clip when omitted) and **`matte`** (scales bolt lengths per area).

## How it works

### 1. Edge extraction (pass `zf_geom`, computed once at pixel 0,0)

- **Channel**: `fromobj_use` selects **Luma** (Rec.709: 0.2126 R + 0.7152 G + 0.0722 B) or **Alpha** of `from_object` (or of the source when `from_object` is absent).
- **Blur FromObj**: radius `r = Blur FromObj * 0.25 * min(W,H)` pixels (0.088 -> about 24 px at 1080p). The channel is blurred with a 9-tap Gaussian-like kernel (center 0.2, axis 0.125, corners 0.075; nearest sampling).
- **Threshold** `T`: an edge is the locus where the blurred channel crosses `T`. The edge score at a probe is `band * clamp(|grad| * 2.5, 0, 1)` with `band = clamp(1 - |v - T| / bw, 0, 1)`, `bw = clamp(0.10 + Blur FromObj, 0.06, 0.5)` and the gradient taken by central differences with step `max(1.5 px, r/2)`. Objects darker than Threshold produce no edges; raising Threshold moves edges inward on smooth objects. `Show: Edges` displays this edge map (white on black) for tuning.
- **Bolts from edges**: `Surface Bolts` (N, 1..28) stratified cells cover the frame (grid of `ceil(sqrt(N*W/H))` columns); `Vary Spacing` jitters each cell position (0 = regular grid, 1 = full-cell random, up to 2). Around each cell position 9 probes (center + axis and diagonal offsets at radius `max(6, 0.045*min(W,H) + r)`) search for the strongest edge hit; hits below score 0.18 are discarded. The **outward normal** is `-grad(blurred channel)` (objects are brighter than Threshold), so bolts leave the object surface.

### 2. Bolt geometry (bounded table: max 140 segments)

- **Length**: `L = Max Length * 0.5*min(W,H) * (1 - Vary Length * hash) * matte_scale`; `matte_scale` is the Luma/Alpha value of the `matte` input at the edge point (point sample, or 9-tap blur with radius `Blur Matte * 0.25 * min(W,H)` when Blur Matte > 0.05), optionally inverted by Invert Matte; without a matte input it is 1. White areas give normal bolts, gray shorter bolts, black no bolts.
- **Direction**: outward normal rotated by a seeded static jitter of ±0.12 rad (`0.24*(hash-0.5)`).
- **Path** (parameter `u` in 0..1 from the edge point to the tip): `P(u) = edge + dir*L*u + perp*L*(j1*sin(pi*u) + j2*sin(2*pi*u) + j3*sin(4*pi*u))` with
  - `j1 = 0.26*Curve Amp*h1 + 0.07*Wrinkle Amp*n1`, `j2 = 0.13*Curve Amp*h2 + 0.09*Wrinkle Amp*n2`, `j3 = 0.05*Wrinkle Amp*(h3 + n3)` (h = seeded static hashes, n = smooth noises of the wiggle phase `Wiggle Start + time*Wiggle Speed`). Curve Amp shapes the general wander, Wrinkle Amp the fine kinks.
  - **Jitter Frames** J: static hashes advance every J frames (`floor(frame/J)*7.31`); J = 0 keeps the same random bolt layout every frame while the wiggle noises still animate with Wiggle Speed. Rand Seed initializes everything.
- **Main bolt**: 3 segments sampled at `u0, u0+du/3, u0+2du/3, u1` where `u0 = Start Offset`, `u1 = clamp(Start Offset + Length, 0, 1)`, `du = u1 - u0` (partial strikes). `End Pointiness` ep gives the taper factor: 1 until `u = 1 - ep`, then linear down to 0 at the tip. `Vary Width` multiplies each segment's width by `1 - Vary Width*0.85*hash`.
- **Core half-width**: `Bolt Width * 0.10 * 0.5*min(W,H)` px (0.07 -> about 3.8 px at 1080p), minimum 0.25 px.
- **Fork**: with probability `Branchiness / (Branchiness + 1)` (default 1 -> 50%, 10 -> 91%, 0 -> never) one fork leaves the main path at `u = u0 + du*(0.30..0.65)` in a direction rotated by `±Branch Angle*(0.35..1.0)` from the main direction; length = `L * Branch Length * (0.35..0.80)` (scaled by du), drawn as 2 segments with a small bend, width 55% of the main bolt (further tapered by End Pointiness) and intensity 0.85. At most one fork per bolt.

### 3. Rendering (final shader)

- **Show: Edges** returns the edge image instead of the lightning.
- **Nearest-segment scan** over the stored table: distance `d` to each segment, local half-width `w = mix(w_start, w_end, t)`. Core = `clamp(w + 0.75 - d, 0, 1) * iw` (solid 1 px anti-aliased core). Glow per channel c: radius `R_c = w + Glow Width*0.25*0.5*min(W,H)*Width_c` (Width Red 0.5, Grn 1, Blue 1.5), weight `clamp(1 - d/R_c, 0, 1)^2 * iw`. The maximum over segments is taken for the core and for each glow channel (no additive blow-out).
- **Light**: `light_c = (core*Zap Bright*Zap Color_c + glow_c*Glow Bright*Glow Color_c) * atm`.
- **Atmosphere** (only when Atmosphere Amp > 0): `n1 = noise3(x/W*F*3, y/W*F*3, time*Speed + Seed*3.7)`, `n2 = noise3(x/W*F*9+5, y/W*F*9+2, (time*Speed + Seed*3.7)*1.6)` with `F = Atmosphere Freq`; `dust = 0.65*n1 + 0.35*Detail*n2`; `atm = clamp(1 + Amp*(dust - 0.5), 0, 4)`.
- **Combine** with background (after `Bg Brightness` b): **Screen** `bg' = clamp(bg*b, 0, 1); out = bg' + light - bg'*light`; **Add** `out = clamp(bg,0,1)*b + light`; **Zap Only** `out = light` (background ignored, base alpha 0).
- **Affect Alpha**: `peak = clamp(max(light), 0, 1)`, `a = clamp(baseA + Affect Alpha*peak*(1 - baseA), 0, 1)` (baseA = background alpha for Screen/Add, 0 for Zap Only).
- **Opacity**: Normal unpremultiplies the stored input with its alpha, composites, and writes premultiplied RGBA with RGB kept within alpha; As Premult uses the stored premultiplied RGB as-is; All Opaque ignores alpha, composites straight RGB and writes alpha 1.
- If neither width nor any brightness is active the geometry pass stores zero segments and the output is just the background times Bg Brightness (Screen at light 0 = background).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| surface_bolts | int | 25 | 1..28 | Number of edge points emitting bolts (docs 1..2000; clean-room cap 28 for the 140-segment table). |
| threshold | float | 0.5 | 0..4 | Edge level of the blurred FromObject channel (docs 0 or greater; cap 4). |
| blur_fromobj | float | 0.088 | 0..4 | Blur radius = value*0.25*min(W,H) px before edge detection (docs 0 or greater; cap 4). |
| fromobj_use | enum | Luma | Luma, Alpha | Channel used to find edges. |
| show | enum | Result | Result, Edges | Result, or the extracted edge image. |
| max_length | float | 0.2 | 0..4 | Full bolt length = Max Length*0.5*min(W,H) px (docs 0 or greater; cap 4). |
| vary_length | float | 0.5 | 0..1 | Random length variation (0 equal, 1 uniform 0..Max Length). |
| vary_spacing | float | 0.5 | 0..2 | Jitter of bolt start around the stratified cell center, in cell widths (docs 0 or greater; cap 2). |
| bolt_width | float | 0.07 | 0..1 | Core half-width = value*0.10*0.5*min(W,H) px (docs 0 or greater; cap 1). |
| vary_width | float | 0 | 0..1 | Random width variation along each bolt. |
| end_pointiness | float | 1 | 0..1 | 0 = equal width to tip, 1 = thins along the whole bolt, 0.5 = starts thinning halfway. |
| wiggle_start | float | 0 | 0..100 | Starting offset of the automatic wiggle (docs 0 or greater; cap 100). |
| wiggle_speed | float | 1 | 0..20 | Speed of automatic wiggle over time (docs 0 or greater; cap 20). |
| jitter_frames | int | 0 | 0..60 | 0 same random layout every frame, 1 new every frame, N new every N frames. |
| rand_seed | float | 0.123 | 0..10000 | Deterministic seed (docs 0 or greater; cap 10000). |
| wrinkle_amp | float | 1 | 0..4 | Scales fine wrinkles and their time wiggle (docs 0 or greater; cap 4). |
| curve_amp | float | 0.5 | 0..4 | Scales the general low-frequency bend of the bolt path (docs 0 or greater; cap 4). |
| branchiness | float | 1 | 0..10 | Fork probability = B/(B+1), at most one fork per bolt (docs 0..10). |
| branch_angle | float | 65 | 0..180 | Maximum fork angle relative to the main bolt (degrees). |
| branch_length | float | 0.5 | 0..3 | Fork length relative to the main bolt distance (docs 0..3). |
| glow_bright | float | 2 | 0..16 | Glow brightness scale (docs 0 or greater; cap 16). |
| glow_color | color | #8080ff | color | Glow RGB color (documented [0.5, 0.5, 1]). |
| glow_width | float | 0.224 | 0..4 | Base glow radius = value*0.25*0.5*min(W,H) px added to the local half-width (docs 0 or greater; cap 4). |
| glow_width_red | float | 0.5 | 0..4 | Relative red glow width. |
| glow_width_grn | float | 1 | 0..4 | Relative green glow width. |
| glow_width_blue | float | 1.5 | 0..4 | Relative blue glow width. |
| zap_bright | float | 1 | 0..16 | Core brightness scale (docs 0 or greater; cap 16). |
| zap_color | color | #ffffff | color | Core RGB color (documented [1, 1, 1]). |
| start_offset | float | 0 | 0..1 | Offset from the bolt start where drawing begins. |
| length | float | 1 | 0..1 | Fraction of the bolt drawn from Start Offset. |
| bg_brightness | float | 1 | 0..8 | Background brightness scale before combining (docs 0 or greater; cap 8). |
| combine | enum | Screen | Screen, Add, Zap Only | How lightning combines with the background. |
| affect_alpha | float | 1 | 0..4 | Adds lightning peak brightness to output alpha (docs 0 or greater; cap 4). |
| blur_matte | float | 0 | 0..4 | Blur radius = value*0.25*min(W,H) px on the matte input (docs 0 or greater; cap 4). |
| invert_matte | bool | false | bool | Inverts the matte. |
| matte_use | enum | Luma | Luma, Alpha | Matte channel used. |
| atmosphere_amp | float | 0 | 0..4 | Dusty atmosphere modulation amplitude (docs 0 or greater; cap 4). |
| atmosphere_freq | float | 2 | 0.1..20 | Atmosphere noise spatial frequency. |
| atmosphere_detail | float | 0.7 | 0..1 | Fine octave detail of the atmosphere noise. |
| atmosphere_seed | float | 0.123 | 0..10000 | Atmosphere noise seed (docs 0 or greater; cap 10000). |
| atmosphere_speed | float | 1 | -20..20 | Atmosphere evolution speed (docs any; cap -20..20). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/alpha handling mode. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| from_object | image | no | Clip whose object edges emit the lightning. Falls back to the source clip when omitted. |
| matte | matte | no | Scales bolt lengths per area (white = full, gray = shorter, black = none). |

## Presets

| Preset | Description |
| --- | --- |
| default_result | Documented defaults: 25 surface bolts, 0.2 max length, forks on ~50% of bolts, Screen over the background. |
| dense_storm | 28-bolt cap, longer bolts, stronger wrinkles, forks on ~67% of bolts. |
| short_sparks | Short thin sparks (0.1 length, 0.04 width), no forks, high length variation. |
| thick_blue_bolts | Thick bolts with wide bright blue glow and many forks. |
| partial_strike | Only the outer 60% of each bolt starting 15% from the edge, combined with Add. |
| dusty_atmosphere | Atmosphere Amp 1.5 dust modulation, Add combine over a dimmed background. |
| zap_only_alpha | Zap Only over black with alpha derived from lightning peak. |
| alpha_edges_pointed | Edges from the FromObject Alpha channel, soft pointed bolts, varied widths. |
| gentle_glow | Straight smooth bolts (Wrinkle Amp 0, Curve Amp 0, Wiggle Speed 0), thin white-cyan glow. |

## Documented approximations and fuel

- Sapphire documents ZapFrom's controls and defaults but not its internal edge detector, RNG, spline, glow kernel or unit scales. NinoCut uses the threshold-crossing edge band, stratified 9-probe edge snapping, outward-normal start direction, 3-harmonic lateral path, quadratic per-channel glow and noise-based atmosphere described above. Unit conventions chosen here: Blur/Max Length/Bolt Width/Glow Width/Blur Matte are fractions of `min(W,H)` (see each parameter), Start is not a parameter of ZapFrom.
- Clean-room caps required by the bounded DSL: `surface_bolts` max 28 (docs 2000), one fork per bolt with probability B/(B+1) (docs Branchiness 0..10 scales fork count), max 140 segments total (3 main + 2 fork segments per bolt), `threshold`/blur/length/width/brightness ranges capped as listed. Shared Sapphire preset/Mocha/motion-blur/OCIO controls and AE-only widgets are not exposed. "Show: Edges" uses a cheap raw-gradient product so very soft (large-blur) edges appear dimmer than in the geometry pass.
- Fuel: the geometry pass does its probing only at pixel (0,0) (at most 28 bolts x 9 probes x 5 blur evaluations = 1260 x 9 taps of the object channel, plus matte taps); all other pixels skip it. The final shader scans at most 140 stored segments with a cheap bounding reject before evaluating glow, plus 2 noise3 calls only when Atmosphere Amp > 0. No CLI render is run by the plugin build; expected to stay within SDK 1.8.0 fuel limits (comparable to Sapphire DissolveZap's 116-segment scan).

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
