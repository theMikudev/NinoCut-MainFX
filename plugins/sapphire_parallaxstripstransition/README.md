# ParallaxStripsTransition

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_parallaxstripstransition` — a single-shader remake of the documented Boris FX Sapphire 2027 **ParallaxStripsTransition** transition (S_ParallaxStripsTransition, category Other Transitions), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_parallaxstripstransition`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA channels)
- Inputs: implicit `source` (outgoing/current layer) and required image input `to` (`--effect-input to=<image>`; incoming/background layer)
- Presets: 8; parameters: 23

## Behavior

- **Progress** runs 0..1. Effective progress <= 0.000001 returns source RGBA unchanged; >= 0.999999 returns `to` RGBA unchanged (nearest at the same pixel). **Transition On from Bg** reverses; **Auto Trans** uses frame/(duration*fps - 1) and stays 0 for single-frame renders.
- **Rectangular Strips** rotates the frame by Angle, partitions rotated space into nx x ny hash cells (nx = round(sqrt(N*W/H)), ny = ceil(N/nx), so at least N strips), jitters each strip center by +/-0.18 cell, sizes it by Size/Rel Height/Size Vary/Depth and grows it over the first 45% using Slow Grow. All strips travel by Strip Speed*1.5*W*(Progress-0.5) along the strip axis; per-strip speed variation adds up to +/-0.08 cell locally. Frontmost (largest depth hash) strip covering a pixel is rendered.
- **Base dissolve** c = clamp((Progress-0.5)*Dissolve Speed+0.5, 0, 1). The base frame crossfades source to to by c. Inside the selected rectangular strip, source and to are each sampled at the strip-refracted coordinate and mixed by c, then blended over the base by visibility = smoothstep(0,fadeSpan,p)*(1-smoothstep(1-fadeSpan,1,p)), fadeSpan = clamp(0.5+0.2*Slow Fade, 0.05, 0.95).
- **Refraction**: inside a strip, content shifts along the strip axis by Shift Amount*W*(1-p)*(0.65+0.45*depth)*(1 +/- Shift Vary), clamped to +/-2W; Z Dist divides rotated sample coordinates around the center. This shift fades to zero toward Progress 1. A bright rim term darkens/brightens strip edges slightly using depth for a glass-like read.
- **Linear Strips** splits width into N jittered columns (Size Vary.x jitters boundaries up to +/-0.35/N) and grows each column symmetrically from the center line. Rank hash orders starts; each strip grows over 58% of the transition (starting at rank*0.42) with growth eased by Slow Grow. Maximum open half-height is 0.5*H*clamp(0.5+Rel Height*1.6667, 0.25, 1.0)*(1+0.25*Size Vary.y*hash), capped at 0.55H. Inside the grown region, to is sampled with vertical refraction shift fading with (1-p), Z Dist zoom and optional Flip Tiles vertical flip; elsewhere source remains.
- **Show** modes render each strip as a gray rectangle (0.22 + 0.68*depth/hash brightness) instead of the result: Strips Over Source keeps untouched source outside strips; Strips Over Black shows black outside strips. **Wrap** applies nearest Tile/Reflect/No sampling per clip for out-of-frame strip coordinates.

## Clean-room math

1. Rotated coordinates (Rectangular): center c = ((W-1)/2,(H-1)/2), theta = radians(Angle), u = dx cos + dy sin, v = -dx sin + dy cos. Grid: nx = max(1,round(sqrt(N*W/H))), ny = max(1,ceil(N/nx)), cw = W/nx, ch = H/ny. Cell lookup coordinates uc = u - StripSpeed*1.5*W*(p-0.5) - shiftU, vc = v - shiftV, where shiftU = AllShift.x*W*cos + AllShift.y*H*sin and shiftV = -AllShift.x*W*sin + AllShift.y*H*cos.
2. Cell candidates: base cell indices iu0 = floor((uc+W/2)/cw), iv0 = floor((vc+H/2)/ch); check 3x3 neighboring cells (ci,cj). Six hashes h1..h6 = hash2(ci*k1+a1, cj*k2+a2) with constants (1.73,0.37),(3.17,4.13),(5.31,1.93),(7.11,2.39),(2.53,9.27),(9.43,6.41) plus Seed*17 mixing. Center U = -W/2 + (ci+0.5+(h1-0.5)*0.36)*cw + extraU, where extraU = clamp(StripSpeed*StripSpeedVary*(h6-0.5)*0.04, -0.08, 0.08)*cw; center V = -H/2 + (cj+0.5+(h2-0.5)*0.36)*ch.
3. Strip dimensions: depth hash dp = h3; depth factor df = 1+0.05*Depth*dp; grow = 0.25+0.75*(clamp(p/0.45,0,1)^(1+2*SlowGrow)). halfW = min(0.5*cw*clamp(0.20+0.80*Size,0.2,0.85)*(1+(h4-0.5)*2*SizeVary.x*0.4)*df*grow, 0.70*cw); halfH = min(0.5*ch*clamp(0.20+1.40*RelHeight,0.2,0.85)*(1+(h5-0.5)*2*SizeVary.y*0.4)*df*grow, 0.70*ch). Local du = uc - centerU, dv = vc - centerV; the covering strip with largest dp wins. Center jitter (0.18) + extra (0.08) + half extent (0.70) < 1 cell guarantees the 3x3 search covers all candidates.
4. Strip refraction: shiftX = clamp(ShiftAmount*(1+(h3-0.5)*2*ShiftVary)*(1-p)*(0.65+0.45*dp)*W, -2W, 2W). Sampled rotated coords su = (u - shiftX)/Z Dist, sv = sign* v/Z Dist where sign = -1 if Flip Tiles and dp>=0.5 else +1. Convert with source center c and to center ct using the same rotation. Base crosses source/to by c; strip color mixes sampled source/to by c then blends over base by visibility. Edge factor e = 1 - smoothstep(0,0.18,min((halfW-|du|)/halfW,(halfH-|dv|)/halfH)); glass tone = 1+0.06*(dp-0.5)*clamp(Depth*0.5,0,1)+0.10*e*(0.4+0.6*dp).
5. Linear Strips: lx = (x+0.5)/W, n0 = floor(lx*N), boundaries bn = n/N + (hash1(n*12.9898+Seed*17)-0.5)*2*SizeVary.x*0.35/N; band = n0-1 if lx < b_n0, n0+1 if lx >= b_{n0+1}, else n0. Rank = hash1(band*7.31+Seed*17*3.1+0.37), hb = hash2(band*5.13+Seed*17*0.3+0.71,3.71), growth duration gd = 0.58, rawg = clamp((p - rank*(1-gd))/gd,0,1), ge = mix(rawg, rawg^2, clamp(SlowGrow*0.5,0,1)); half = min(ge*0.5*H*clamp(0.5+RelHeight*1.6667,0.25,1.0)*(1+0.25*SizeVary.y*hb), 0.55*H). Inside |y-cy| <= half, to sample = (tcx + (x-cx)/Z Dist, tcy + ((y-cy)-shiftY)/Z Dist with optional vertical flip about tcy when Flip Tiles and hb>=0.5); shiftY = clamp(ShiftAmount*(1+(hb-0.5)*2*ShiftVary)*(1-p)*(0.65+0.45*hb)*H, -2H, 2H). Else source.
6. Coverage/wrap: a sample is valid if inside [0,W-1]x[0,H-1] or Wrap is not No. No leaves out-of-frame as zero; Tile maps mod(c,size); Reflect mirrors with period 2*(size-1). All lookups are nearest (filter 0).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0.5 | 0..1 | Transition ratio 0..1. Effective 0 returns source exactly; effective 1 returns to exactly. Transition On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Transition Off to Bg" | Transition Off to Bg, Transition On from Bg | Transition Off to Bg transitions from source to to; Transition On from Bg computes 1 - Progress. |
| auto_trans | bool | false | bool | Off: drive the transition with Progress. On: compute progress automatically as frame/(duration*fps-1), clamped 0..1. |
| mode | enum | "Rectangular Strips" | Rectangular Strips, Linear Strips | Rectangular Strips: 3D-style refracting glass rectangles shift across the transition and dissolve source into to. Linear Strips: full-height vertical strips grow from the center line to reveal to. |
| dissolve_speed | float | 3 | 1..10 | Compresses the base source/to crossfade around the midpoint: c = clamp((Progress-0.5)*Dissolve Speed+0.5, 0, 1). 1 dissolves over the whole transition; higher values finish mixing sooner. |
| n_strips | int | 50 | 1..1000 | Number of strips. Rectangular Strips builds an approximately N-cell rotated hash grid (at least N cells); Linear Strips uses N vertical columns. |
| size | float | 0.35 | 0.01..4 | Strip size driver. Rectangular Strips maps Size to strip width relative to cell width via clamp(0.20+0.80*Size, 0.2, 0.85); Linear Strips is width-partitioned and does not use Size. |
| rel_height | float | 0.3 | 0.001..4 | Strip height relative to strip width in Rectangular mode (mapped to cell height via clamp(0.20+1.40*Rel Height, 0.2, 0.85)). In Linear mode scales maximum vertical growth via clamp(0.5+Rel Height*1.6667, 0.25, 1.0); the default 0.3 reaches full height. |
| size_vary | vec2 | [0.1,0.1] | vec2 | [width,height] random size variation. Rectangular: per-strip size factor 1+/-0.4*Size Vary*hash. Linear: X jitters column boundaries up to +/-0.35/columns; Y extends grown strip height by up to +25%. Components clamp to 0..1. |
| angle | float | 0 | -360..360 | Angle of the strip field and direction of strip movement/refraction in Rectangular Strips. 0 = horizontal strips sliding along +X. Ignored in Linear Strips, which are always vertical full-height columns. |
| depth | float | 2 | 0..8 | 3D parallax look: higher depth hashes (front strips) are enlarged by up to +5% per unit and move faster; frontmost strip wins overlap. Also scales the subtle per-depth glass tone. Clamped 0..8. |
| strip_speed | float | 0.4 | -8..8 | Speed of strip travel along Angle in Rectangular mode: all strips shift by Strip Speed*1.5*W*(Progress-0.5). Negative reverses direction. Strip Speed does not affect internal refraction shift. |
| strip_speed_vary | float | 0 | 0..4 | Adds per-strip random speed offset to Rectangular strips: clamp(Strip Speed*Strip Speed Vary*(hash-0.5)*0.04, -0.08, 0.08) cell widths around the global travel. |
| shift_amount | float | 0.6 | -8..8 | Image refraction shift inside each strip along its major axis. The shift fades to zero as Progress approaches 1: shift = Shift Amount*W*(1-Progress)*(0.65+0.45*depth) (frame heights in Linear mode), clamped to +/-2 frame extents. |
| shift_vary | float | 0 | 0..4 | Makes Shift Amount vary per strip by 1 +/- Shift Vary*(hash-0.5)*2 using the strip hash. |
| all_strips_shift | vec2 | [0,0] | vec2 | Translates the entire Rectangular strip field by [x,y] frame fractions. Components clamp to -4..4. Ignored in Linear mode. |
| z_dist | float | 1 | 0.001..16 | Zooms the source image before/during strip refraction. Sample coordinates are divided by Z Dist around the frame center: values below 1 zoom in, above 1 zoom out. Applied in both modes. |
| show | enum | "Result" | Result, Strips Over Source, Strips Over Black | Result renders the transition. Strips Over Source / Strips Over Black draw each strip as a gray rectangle whose brightness rises with depth, over the untouched source or black, for inspecting coverage and layout. |
| slow_fade | float | 0.9 | 0..2 | Makes Rectangular strip visibility fade in/out more gradually over the transition. Fade span = clamp(0.5+0.2*Slow Fade, 0.05, 0.95); strips fade in over [0,span] and out over [1-span,1]. 0 gives the fastest 50% linear-ish fade; ignored in Linear mode. |
| slow_grow | float | 0.9 | 0..2 | Slows early strip growth. Rectangular mode uses exponent 1+2*Slow Grow to grow strip rectangles over the first 45% of the transition; Linear mode blends linear to quadratic growth over the per-strip growth phase. |
| wrap | enum | "Reflect" | No, Tile, Reflect | Sampling outside each clip frame: No = transparent/black uncovered, Tile = repeat, Reflect = mirrored repeat. |
| seed | float | 0.123 | 0..1000 | Repeatable hash seed for strip placement, depth, sizes, speed variance, Linear band order and vertical flips. |
| flip_tiles | bool | false | bool | Flips the across-strip sampling coordinate vertically (perpendicular to strip travel) for strips whose depth/band hash is >= 0.5, giving a consistent alternating tile look. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | image | yes | Outgoing / foreground clip; starts the transition at progress 0. |
| to | image | yes | Incoming / background clip supplied with `--effect-input to=<png>`; ends the transition at progress 1. |

## Presets

| Preset | Parameters | Description |
| --- | --- | --- |
| classic_parallax | `{"progress":0.5,"mode":"Rectangular Strips","n_strips":50,"size":0.35,"rel_height":0.3,"size_vary":[0.1,0.1],"depth":2,"strip_speed":0.4,"shift_amount":0.6,"dissolve_speed":3,"wrap":"Reflect"}` | Documented defaults at 50%: Rectangular Strips, N Strips 50, Size 0.35, Rel Height 0.3, Size Vary [0.1,0.1], Depth 2, Dissolve Speed 3, Reflect wrap. |
| linear_reveal | `{"progress":0.5,"mode":"Linear Strips","n_strips":28,"rel_height":0.3,"size_vary":[0.2,0.3],"slow_grow":1.2,"slow_fade":0.9,"wrap":"Reflect"}` | Linear Strips: 28 full-height columns grow from the center line to reveal the incoming clip with slow grow 1.2. |
| dense_glass | `{"progress":0.5,"n_strips":180,"size":0.28,"rel_height":0.45,"size_vary":[0.6,0.5],"depth":5,"shift_amount":1.1,"shift_vary":0.8,"strip_speed":0.7,"strip_speed_vary":1.5,"z_dist":0.85,"slow_grow":1.1}` | Many small refractive strips (N 180, Size 0.28, Rel Height 0.45) with strong refraction shift and deep parallax. |
| tilted_sweep | `{"progress":0.45,"angle":28,"n_strips":72,"size":0.4,"rel_height":0.22,"size_vary":[0.4,0.8],"depth":3.5,"strip_speed":0.9,"shift_amount":0.9,"wrap":"Tile","dissolve_speed":4,"z_dist":1.1}` | Tilted 28-degree strips sweeping left-to-right with vertical height variation, fast dissolve and tiled wrap. |
| linear_show_strips | `{"progress":0.4,"mode":"Linear Strips","show":"Strips Over Black","n_strips":16,"rel_height":0.32,"size_vary":[0.3,0.4],"slow_grow":0.8}` | Diagnostic view: Strips Over Black with 16 growing Linear columns at 40%. |
| rect_show_source | `{"progress":0.35,"show":"Strips Over Source","n_strips":40,"size":0.35,"rel_height":0.3,"depth":2.5,"strip_speed":0.2}` | Diagnostic view: 40 horizontal glass strips shown as gray boxes over source at 35%. |
| slow_dissolve_strip_shift | `{"progress":0.5,"dissolve_speed":1.25,"n_strips":120,"size":0.32,"rel_height":0.35,"size_vary":[0.7,0.6],"depth":4,"strip_speed":0.8,"strip_speed_vary":2.2,"shift_amount":1.2,"shift_vary":1.2,"all_strips_shift":[0.4,-0.2],"slow_fade":2,"slow_grow":1.4,"z_dist":0.9,"flip_tiles":true}` | Slow 1.25-speed base dissolve, dense random strips moved by All Strips Shift [0.4,-0.2], Strip Speed Vary 2.2 and Slow Fade 2. |
| reverse_linear | `{"progress":0.25,"transition_dir":"Transition On from Bg","mode":"Linear Strips","n_strips":40,"size_vary":[0.5,0.4],"slow_grow":0.6,"wrap":"Tile","seed":2.4}` | Reverse transition (Transition On from Bg) at Progress 0.25 -> effective 0.75, Linear Strips 40 columns with randomized boundaries and tiled wrap. |

## Clean-room approximations and fuel

- Sapphire documents controls and defaults but not internal formulas. The hash-grid strip placement, 3x3 candidate search, depth hashing, cell-relative Size/Rel Height remapping (instead of raw image widths), linear column growth, visibility envelope and refraction/zoom equations are clean-room NinoCut choices.
- Size and Rel Height are remapped relative to strip cell dimensions so that the 3x3 search always finds every overlapping rectangular strip while keeping fuel bounded; the vendor describes Size in image-widths and allows N up to 1000 randomly placed strips. Rectangular strips display at least N grid cells, not exactly N if N is not divisible by nx.
- Linear strips are always vertical, full-height-grown columns partitioned across x; Angle, All Strips Shift, Strip Speed, Strip Speed Vary and Slow Fade apply only to Rectangular mode. Show modes display gray previews only on intermediate frames.
- The documented Flip Tiles checkbox is approximated by flipping the across-strip sampling coordinate (or Linear to-sample vertical axis) on strips with hash >= 0.5 when enabled. Ensure Full Coverage is not a manifest button; increase N Strips, or use Linear mode, for coverage.
- The documented ranges for Size, Rel Height, Angle, Strip Speed, Shift Amount and Seed are 0 or greater/any; NinoCut bounds them (Size 0.01..4, Rel Height 0.001..4, Angle -360..360, Depth 0..8, Strip Speed -8..8, Speed Vary 0..4, Shift Amount -8..8, Shift Vary 0..4, All Strips Shift components -4..4, Z Dist 0.001..16, Slow Fade/Grow 0..2, Seed 0..1000, N Strips 1..1000).
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All sampling is nearest (filter 0).

- **Fuel / limits:** Single pass, no buffers/state, nearest sampling only. Rectangular mode checks 3x3 candidate cells (9 hashes of 6 hash2 values each) per pixel, then reads 8 nearest frame channels for the base and, only when covered and Show=Result, up to 8 more for strip refraction = at most 16 image reads per pixel. Linear mode reads 4 base channels plus, inside open strips, 4 target channels = at most 8 reads. No loops beyond the 3x3 cell search (9 candidates). Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
