# ZapTo

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_zapto` (clean-room remake of Boris FX Sapphire 2027 **ZapTo**, `S_ZapTo`, category Lightning Zaps). Output is `rgba8`, same dimensions. The main source clip is the **background**. Two optional inputs: **`to_object`** (edges of objects in this clip attract the lightning; falls back to the source clip when omitted) and **`mask`** (controls which edges attract the lightning: white = normal, gray = scaled down, black = not used).

## How it works

### 1. Edge extraction and target selection (pass `zt_targets`, computed once at pixel 0,0)

- **Channel**: `toobj_use` selects **Luma** (Rec.709: 0.2126 R + 0.7152 G + 0.0722 B) or **Alpha** of `to_object` (or of the source when `to_object` is absent).
- **Blur ToObj**: radius `r = Blur ToObj * 0.25 * min(W,H)` pixels (0.0224 -> about 6 px at 1080p). The channel is blurred with a 9-tap Gaussian-like kernel (center 0.2, axis 0.125, corners 0.075; nearest sampling).
- **Threshold** `T`: an edge is where the blurred channel crosses `T`. Edge score at a probe: `band * clamp(|grad| * 2.5, 0, 1)`, `band = clamp(1 - |v - T| / bw, 0, 1)`, `bw = clamp(0.10 + Blur ToObj, 0.06, 0.5)`, gradient by central differences with step `max(1.5 px, r/2)`. Objects darker than Threshold produce no edges; larger thresholds move edges inward on smooth objects. `Show: Edges` displays this edge map (white on black) for tuning.
- **Start**: `start` is a vec2 offset from the frame center in units of `0.5*min(W,H)` (clamped ±8); [0,0] is the frame center.
- **Surface Points** P (1..24): P rays leave Start at evenly spaced angles `2*pi*(p + 0.5 + 0.7*(hash - 0.5))/P` plus a seeded global rotation. Along each ray 5 probes at radii `Max Dist * 0.5*min(W,H) * {0.30, 0.48, 0.66, 0.82, 0.96}` are scored; probes outside the frame are skipped, so Max Dist truncates the search radius (0 or tiny values produce no targets).
- **Facing**: outward normal is `-grad(blurred channel)` (objects are brighter than Threshold). `facing = dot(outward, normalize(Start - probe))`; weight `smoothstep(-0.10, 0.50, facing)` keeps edges whose outward side faces Start (the near side of objects).
- **Mask** (only when the `mask` input exists): sampled at the probe (point sample, or 9-tap blur with radius `Blur Matte * 0.25 * min(W,H)` when Blur Matte > 0.05), Luma/Alpha by Matte Use, optionally inverted; the clamped value multiplies the score.
- Total score = edge score * facing weight * mask; the best probe per ray is kept if its score exceeds 0.16, otherwise that surface point is unused.

### 2. Bolt geometry (pass `zt_geom`, bounded table: max 140 segments)

- **Number of trunks**: every bolt connects Start to every valid surface point, so trunks = `min(Surface Points * Bolts, 24)`; trunk i targets surface point `i mod P`. With default P = 10 and Bolts = 1 there are up to 10 trunks from Start to 10 edges.
- **Trunk path** (parameter `u` in 0..1 from Start to the target edge point): `P(u) = Start + (T - Start)*u + perp*L*(j1*sin(pi*u) + j2*sin(2*pi*u) + j3*sin(4*pi*u))`, `L = |T - Start|`, `perp` = unit perpendicular. `j1 = 0.20*Wrinkle*n1 + 0.07*Wrinkle*n2`, `j2 = 0.11*Wrinkle*n3 + 0.07*Wrinkle*n4`, `j3 = 0.045*Wrinkle*(n5 + n6)` with seeded static hashes advanced every J = Jitter Frames frames and smooth noises of the wiggle phase `Wiggle Start + time*Wiggle Speed`. Wrinkle Amp 0 gives straight bolts.
- **Draw range**: `u0 = Start Offset`, `u1 = clamp(Start Offset + Length, 0, 1)`, `du = u1 - u0`; 5 samples at `u0 + k*du/4` give 4 segments. **End Pointiness** ep: full width until `u = 1 - ep`, then linear to 0 at the target point (default 0.25 = the last 25% near the edge point thins). **Vary Width** multiplies each segment's width by `1 - Vary Width*0.85*hash`.
- **Core half-width**: `Bolt Width * 0.10 * 0.5*min(W,H)` px (0.07 -> about 3.8 px at 1080p), minimum 0.25 px.
- **Fork**: with probability `Branchiness / (Branchiness + 2)` (default 1 -> 33%; 0 -> never; bounded by the remaining table slots) a fork leaves the trunk at `u = u0 + du*(0.35..0.70)`, rotated by `±Branch Angle*(0.35..1.0)` from the Start-to-target direction, length = `L * Branch Length * (0.35..0.75)`, drawn as 2 segments with a small bend, width 55% of the main bolt (further tapered by End Pointiness), intensity 0.85.

### 3. Rendering (final shader)

- **Show: Edges** returns the edge image instead of the lightning.
- **Nearest-segment scan** over the stored table: distance `d` to each segment, local half-width `w = mix(w_start, w_end, t)`. Core = `clamp(w + 0.75 - d, 0, 1) * iw`. Glow per channel c: radius `R_c = w + Glow Width*0.25*0.5*min(W,H)*Width_c` (Width Red 0.5, Grn 1, Blue 1.5), weight `clamp(1 - d/R_c, 0, 1)^2 * iw`. Maximum across segments for the core and each glow channel.
- **Light**: `light_c = (core*Zap Bright*Zap Color_c + glow_c*Glow Bright*Glow Color_c) * atm`.
- **Atmosphere** (only when Atmosphere Amp > 0): `n1 = noise3(x/W*F*3, y/W*F*3, time*Speed + Seed*3.7)`, `n2 = noise3(x/W*F*9+5, y/W*F*9+2, (time*Speed + Seed*3.7)*1.6)`; `dust = 0.65*n1 + 0.35*Detail*n2`; `atm = clamp(1 + Amp*(dust - 0.5), 0, 4)`.
- **Combine** with background (after `Bg Brightness` b): **Screen** `bg' = clamp(bg*b, 0, 1); out = bg' + light - bg'*light`; **Add** `out = clamp(bg,0,1)*b + light`; **Zap Only** `out = light` (background ignored, base alpha 0).
- **Affect Alpha**: `peak = clamp(max(light), 0, 1)`, `a = clamp(baseA + Affect Alpha*peak*(1 - baseA), 0, 1)` (baseA = background alpha for Screen/Add, 0 for Zap Only).
- **Opacity**: Normal unpremultiplies the stored input with its alpha, composites, and writes premultiplied RGBA with RGB kept within alpha; As Premult uses stored premultiplied RGB as-is; All Opaque ignores alpha, composites straight RGB and writes alpha 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| surface_points | int | 10 | 1..24 | Target points along ToObject edges (docs 1..500; cap 24). |
| bolts | int | 1 | 1..8 | Independent bolts; trunks = min(Surface Points * Bolts, 24) (docs 1..200; cap 8). |
| start | vec2 | [0, 0] | -8..8 per component | Start position offset from frame center in units of 0.5*min(W,H). |
| max_dist | float | 2 | 0..20 | Maximum target distance from Start in units of 0.5*min(W,H) (docs 0 or greater; cap 20). |
| threshold | float | 0.5 | 0..4 | Edge level of the blurred ToObject channel (docs 0 or greater; cap 4). |
| blur_toobj | float | 0.0224 | 0..4 | Blur radius = value*0.25*min(W,H) px before edge detection (docs 0 or greater; cap 4). |
| toobj_use | enum | Luma | Luma, Alpha | Channel used to find edges. |
| show | enum | Result | Result, Edges | Result, or the extracted edge image. |
| bolt_width | float | 0.07 | 0..1 | Core half-width = value*0.10*0.5*min(W,H) px (docs 0 or greater; cap 1). |
| vary_width | float | 0 | 0..1 | Random width variation along each bolt. |
| end_pointiness | float | 0.25 | 0..1 | Taper: 0 = equal width to the target, 1 = thins along the whole bolt, 0.25 = thins the last 25%. |
| wiggle_start | float | 0 | 0..100 | Starting offset of the automatic wiggle (docs 0 or greater; cap 100). |
| wiggle_speed | float | 1 | 0..20 | Speed of automatic wiggle over time (docs 0 or greater; cap 20). |
| jitter_frames | int | 0 | 0..60 | 0 same layout every frame, 1 new every frame, N new every N frames. |
| rand_seed | float | 0.123 | 0..10000 | Deterministic seed (docs 0 or greater; cap 10000). |
| wrinkle_amp | float | 1 | 0..4 | Scales lateral bends and time wiggle (0 = straight bolts; docs 0 or greater; cap 4). |
| branchiness | float | 1 | 0..20 | Fork probability = B/(B+2), at most one fork per trunk (docs 0..20). |
| branch_angle | float | 65 | 0..180 | Maximum fork angle relative to the Start-to-target direction (degrees). |
| branch_length | float | 0.5 | 0..3 | Fork length relative to the Start-to-target distance (docs 0..3). |
| glow_bright | float | 2 | 0..16 | Glow brightness scale (docs 0 or greater; cap 16). |
| glow_color | color | #8080ff | color | Glow RGB color (documented [0.5, 0.5, 1]). |
| glow_width | float | 0.224 | 0..4 | Base glow radius = value*0.25*0.5*min(W,H) px added to the local half-width (docs 0 or greater; cap 4). |
| glow_width_red | float | 0.5 | 0..4 | Relative red glow width. |
| glow_width_grn | float | 1 | 0..4 | Relative green glow width. |
| glow_width_blue | float | 1.5 | 0..4 | Relative blue glow width. |
| zap_bright | float | 1 | 0..16 | Core brightness scale (docs 0 or greater; cap 16). |
| zap_color | color | #ffffff | color | Core RGB color (documented [1, 1, 1]). |
| start_offset | float | 0 | 0..1 | Offset from Start where drawing begins. |
| length | float | 1 | 0..1 | Fraction of the bolt drawn from Start Offset. |
| bg_brightness | float | 1 | 0..8 | Background brightness scale before combining (docs 0 or greater; cap 8). |
| combine | enum | Screen | Screen, Add, Zap Only | How lightning combines with the background. |
| affect_alpha | float | 1 | 0..4 | Adds lightning peak brightness to output alpha (docs 0 or greater; cap 4). |
| blur_matte | float | 0.05 | 0..4 | Blur radius = value*0.25*min(W,H) px on the mask input (docs 0 or greater; cap 4). |
| invert_matte | bool | false | bool | Inverts the mask. |
| matte_use | enum | Luma | Luma, Alpha | Mask channel used. |
| atmosphere_amp | float | 0 | 0..4 | Dusty atmosphere modulation amplitude (docs 0 or greater; cap 4). |
| atmosphere_freq | float | 2 | 0.1..20 | Atmosphere noise spatial frequency. |
| atmosphere_detail | float | 0.7 | 0..1 | Fine octave detail of the atmosphere noise. |
| atmosphere_seed | float | 0.123 | 0..10000 | Atmosphere noise seed (docs 0 or greater; cap 10000). |
| atmosphere_speed | float | 1 | -20..20 | Atmosphere evolution speed (docs any; cap -20..20). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/alpha handling mode. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to_object | image | no | Clip whose object edges attract the lightning. Falls back to the source clip when omitted. |
| mask | matte | no | Scales edge attraction (white = normal, gray = scaled down, black = not used). |

## Presets

| Preset | Description |
| --- | --- |
| default_result | Documented defaults: 1 bolt from frame center forking to 10 surface points, Screen over the background. |
| twin_bolts | 2 independent bolts (up to 20 trunks) with slightly thicker cores and stronger forks. |
| corner_strike | Start at the upper-left corner (-1.6, -0.9 half-min units) with Max Dist 3.2 reaching across the frame. |
| thick_blue_glow | Thick bolts with wide bright blue glow, 16 surface points and 2 bolts. |
| partial_strike | Only the inner 55% of each bolt starting at 10% from Start, Add combine. |
| short_range | Max Dist 0.9, 8 surface points, short pointed bolts with fewer forks and stronger wrinkles. |
| dusty_atmosphere | Atmosphere Amp 1.8 dust modulation, Add combine over a dimmed background. |
| zap_only_alpha | Zap Only over black with alpha derived from lightning peak. |
| gentle_straight_glow | Straight smooth bolts (Wrinkle Amp 0, Wiggle Speed 0), 6 surface points, thin white-cyan glow, no forks. |

## Documented approximations and fuel

- Sapphire documents ZapTo's controls and defaults but not its internal edge detector, surface-point search, RNG, spline, glow kernel or unit scales. NinoCut uses the threshold-crossing edge band, radial 5-probe search around Start, facing filter, 3-harmonic path, quadratic per-channel glow and noise-based atmosphere described above. Unit conventions chosen here: Start is an offset from frame center in `0.5*min(W,H)` units; Max Dist = value * `0.5*min(W,H)` px; Blur ToObj / Bolt Width / Glow Width / Blur Matte are fractions of `min(W,H)` as listed.
- Clean-room approximations and caps: `surface_points` max 24 (docs 500), `bolts` max 8 (docs 200), total trunks = min(P*B, 24) and max 140 segments (4 trunk + up to 2 fork segments per trunk), at most one fork per trunk with probability B/(B+2) (docs Branchiness 0..20), glow width factors, and range caps as listed. Shared Sapphire preset/Mocha/motion-blur/OCIO controls and AE-only widgets ("Show Max Dist") are not exposed. Targets are searched on 5 discrete radii per ray, not on an exact contour. "Show: Edges" uses a cheap raw-gradient product so very soft (large-blur) edges appear dimmer than in the target pass.
- Fuel: the target pass runs only at pixel (0,0) (at most 24 rays x 5 probes x 5 blur evaluations = 600 x 9 taps of the ToObject channel, plus mask taps); the geometry pass is arithmetic only at pixel (0,0); all other pixels skip both. The final shader scans at most 140 stored segments with a cheap bounding reject before evaluating glow, plus 2 noise3 calls only when Atmosphere Amp > 0. No CLI render is run by the plugin build; expected to stay within SDK 1.8.0 fuel limits.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
