# CC Threads

NinoCut MainFX effect `com.themikudev.mainfx.cc_threads` (After Effects 27.0.1 Cycore CC Threads, catalog `fx-native-cc-threads`).

CC Threads generates a pattern of interleaved threads that can serve as animated or static backgrounds. Adobe documents Width and Height (dimensions of the threads), Overlaps (how many threads each thread overlaps; cannot be animated), Direction (orientation in degrees, rotated around Center), Center, Coverage (100 = threads cover almost 100% of their designated area with minimal gaps; 50 = 50% coverage leaving 25% gaps on each side), Shadowing (amount of shadow threads cast on underlying threads, "a kind of ambient-illumination light model") and Texture (adds a textured feel and enhances contrast between perpendicular threads). The manual gives no internal algorithm, colors or defaults; NinoCut implements a deterministic closed-form weave.

## Behavior

- **Pattern coordinates:** `P = (x - center.x*width, y - center.y*height)` is rotated by `direction` degrees around Center: `u = Px*cos + Py*sin` (across warp / along weft), `v = -Px*sin + Py*cos` (along warp / across weft). **Warp** threads are the vertical strands centered at `u = i * Width`; **weft** threads are the horizontal strands centered at `v = j * Height`. Direction rotates the whole weave with Center as its pivot; moving Center shifts the pattern relative to the layer.
- **Cells and coverage:** `wu = u/Width + 0.5`, `wv = v/Height + 0.5`; nearest warp index `iw = floor(wu)`, weft index `jw = floor(wv)`; across-thread offsets `au = wu - iw - 0.5`, `bv = wv - jw - 0.5` in cell units, so pixel distances from the thread center lines are `du = |au| * Width` and `dv = |bv| * Height`. With `c = coverage/100`, thread half-widths are `pw = 0.5*c*Width` and `ph = 0.5*c*Height`. Strip coverages use a 1-pixel anti-aliased edge: `mw = clamp(pw - du + 0.5, 0, 1)`, `mh = clamp(ph - dv + 0.5, 0, 1)`. At Coverage 100 threads almost touch (`pw = Width/2`, gap 0); at Coverage 50 the gap between neighboring threads is 50% of the cell (25% on each side), exactly matching Adobe's reference values. Coverage 0 leaves only the dark ground.
- **Interleaving & Overlaps:** At a crossing (warp `iw`, weft `jw`) the over/under parity is `par = mod(floor(iw/L) + floor(jw/L), 2)` with `L = clamp(round(overlaps), 1, 8)`. When `par = 1` the warp is on top, otherwise the weft is on top. `L = 1` yields a classic checkerboard plain weave; `L = 2` switches every two threads in a basket-like weave; larger `L` produces longer floats. Overlaps is an integer control marked non-animatable, matching Adobe's documented restriction.
- **Rounded threads:** Each thread is shaded like a cylinder across its width: `q = clamp(du/pw, 0, 1)`, `cyl = sqrt(max(1 - q^2, 0))`; brightness `sh = 0.26 + 0.68*cyl + 0.16*cyl^5` (dark at the edges, bright with a soft specular ridge at the center). Because threads are centered on cell boundaries this profile is continuous across the pattern.
- **Shadowing (0..100, ambient occlusion model):** Let `s = shadowing/100`. The top thread only darkens what lies outside its own strip (the flood under it is covered by the top thread): distances past the top strip edge are `dw = max(du - pw, 0)` for a top warp and `dh = max(dv - ph, 0)` for a top weft. Two exponential lobes (wide soft ambient term with scale `0.16*spacing + 1` px and a tight contact term with `0.05*spacing + 0.5` px) give shadow factor `1 - s*(0.45*exp(-d/scale1) + 0.35*exp(-d/scale2))` clamped to 0..1. At a crossing where the warp is on top, the weft beneath is multiplied by the warp shadow; where the weft is on top, the warp beneath is multiplied by the weft shadow. In gaps, the dark blue-black ground (`rgb = (0.030, 0.0306, 0.033)`) is darkened by both nearby thread edges: `1 - s*0.55*(exp(-dw/(0.12*Width+1)) + exp(-dh/(0.12*Height+1)))` clamped to 0.08..1.
- **Texture (0..100, `t = texture/100`):** Along-thread fiber striation `fib_w = 0.5 + 0.5*sin(au*16 + 1.6*sin(v*0.09 + iw*1.3) + iw*2.1)` (and the analogous weft term across `bv`), plus smooth value-noise grain `noise2(v*0.22 + 3.1, iw*5.7 + 1.3, seed 11)` for warp and `noise2(u*0.22 + 7.3, jw*4.9 + 2.7, seed 17)` for weft. Brightness multiplier `mod = mix(1, 0.70 + 0.60*(0.55*fib + 0.45*grain), t)`. Texture also separates perpendicular thread tints: warp = `(1, 1 - 0.06t, 1 - 0.16t)` (warmer) and weft = `(1 - 0.20t, 1 - 0.10t, 1)` (cooler), so at full Texture warp threads read warm ivory and weft threads cool blue-gray, enhancing the contrast between perpendicular strands.
- **Compositing:** If both strips cover the pixel, the top thread fills it and the lower thread's color times its shadow shows through the top thread's anti-aliased edge: `out = mix(bottom*shadow, top, m_top)`. If only one strip covers, that thread is shown; otherwise the shadowed ground is shown.
- **Output:** Full-frame opaque RGBA8 (`a = 1`), same dimensions as the source, clamped 0..1. The effect is fully procedural and reads neither source pixels nor extra inputs; it runs one analytic loop-free shader per pixel.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| width | float | 28 | 2..512 (px) | Horizontal spacing (cell width) of the vertical warp threads in pixels. |
| height | float | 28 | 2..512 (px) | Vertical spacing (cell height) of the horizontal weft threads in pixels. |
| overlaps | int | 2 | 1..8 | Number of threads each thread overlaps before passing under: the over/under parity flips every Overlaps warp cells and Overlaps weft cells. Cannot be animated. |
| direction | float | 0 | -360..360 (degrees) | Rotation of the whole weave in degrees around Center. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Rotation pivot and pattern origin in normalized layer coordinates (0..1 = layer width/height). |
| coverage | float | 80 | 0..100 (percent) | How much area each thread covers in its designated cell. 100 makes threads fill almost the entire cell (minimal gaps); 50 leaves a gap half the cell wide (25% on each side). |
| shadowing | float | 60 | 0..100 (percent) | Strength of the ambient-occlusion style shadow a top thread casts on the thread and gap beneath it near its edges. |
| texture | float | 40 | 0..100 (percent) | Adds fiber striation and grain along each thread and increases the tint/brightness contrast between perpendicular warp (warm) and weft (cool) threads. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_weave | Even 28 px plain basket weave with 2-thread overlaps. | width=28, height=28, overlaps=2, direction=0, center=[0.5,0.5], coverage=80, shadowing=60, texture=40 |
| twill_diagonal | 20-degree rotated tight weave with single-thread overlaps and strong texture. | width=24, height=24, overlaps=1, direction=20, center=[0.5,0.5], coverage=88, shadowing=75, texture=65 |
| basket_weave | Chunky 32 px weave with 3-thread overlaps. | width=32, height=32, overlaps=3, direction=0, center=[0.5,0.5], coverage=78, shadowing=55, texture=30 |
| fine_silk | Fine 12 px threads with high coverage and strong fiber texture. | width=12, height=12, overlaps=2, direction=0, center=[0.5,0.5], coverage=92, shadowing=35, texture=80 |
| dramatic_shadow | Wide threads with full shadowing and a -15 degree tilt. | width=36, height=36, overlaps=2, direction=-15, center=[0.5,0.5], coverage=70, shadowing=100, texture=50 |
| loose_mesh | Loose asymmetric mesh with 55% coverage and 4-thread overlaps. | width=20, height=28, overlaps=4, direction=0, center=[0.5,0.5], coverage=55, shadowing=30, texture=20 |

## Defaults and fidelity notes

Adobe documents no numeric defaults, thread colors or weaving algorithm for CC Threads. NinoCut defines: Width `28 px` (2..512), Height `28 px` (2..512), Overlaps `2` (1..8, non-animatable), Direction `0` degrees (-360..360), Center `[0.5, 0.5]`, Coverage `80` percent (0..100), Shadowing `60` percent (0..100), Texture `40` percent (0..100). The rotation convention, checker/block parity, cylinder shading, dual-exponential ambient shadow and fiber/grain texture are NinoCut's own design because Adobe's internal operation is undocumented. The original supports 32-bpc; NinoCut outputs premultiplied (here fully opaque) RGBA8.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.cc_threads `
  --effect-preset classic_weave --session-id <ID> --json
```

Animate Direction for a slowly rotating weave, or Coverage/Texture for a "weaving in" look:

```json
{"direction":{"keyframes":[{"frame":0,"value":0},{"frame":120,"value":45}],"interpolation":"linear"},"coverage":{"keyframes":[{"frame":0,"value":20},{"frame":30,"value":85}],"interpolation":"ease"}}
```

Overlaps cannot be keyframed (non-animatable), matching After Effects.