# Rowbyte Dot Pixels

NinoCut MainFX effect `com.themikudev.mainfx.rowbyte_dot_pixels`. Clean-room remake of the documented **Rowbyte Dot Pixels** (TV Distortion Bundle) controls from `research/parts/vendor_rowbyte_b.md`; no vendor source or binaries were used. Official defaults, ranges and internal formulas are unpublished, so values below are explicit clean-room definitions.

## Function

Pixelates an image into circles and rings for LED-screen, halftone and porous-surface looks. Blocks can receive spherical or ring shading, gaps can stay transparent or be filled with a background color, and the result can be blended with the original.

## Behavior and formulas

- **Block grid:** square cells of `Dimension Factor` px. Cell index `(floor(x/d), floor(y/d))`; local coords `lx = fract(x/d) - 0.5`, `ly = fract(y/d) - 0.5`; radial distance `dist = 2*hypot(lx, ly)` (0 at center, 1 at edge midpoint). The cell color is the nearest source sample at the block center `((ix+0.5)*d - 0.5, (iy+0.5)*d - 0.5)`, clamped at frame edges.
- **Outer/Inner Radius:** dot radius `ro = clamp(1 - Outer Radius/100, 0.02, 1)` (increasing Outer Radius shrinks the dot as documented); ring hole radius `ri = clamp(Inner Radius/100, 0, 0.98) * ro` (increasing Inner Radius thins the ring; 0 gives solid circles).
- **Coverage:** about 0.75 px of antialiasing, `aa = max(0.75/d, 0.001)`; outer coverage `1 - smoothstep(max(ro-aa, 0.0001), ro+aa, dist)`; inner hole coverage `smoothstep(max(ri-aa, 0.0001), ri+aa, dist)` when `ri > 0` else 1; final `cov = outer * inner`.
- **Shading:** amount `s = Shading/100`; 0 leaves the cell color unscaled. **Spherical:** normalized radius `rn = clamp(dist/ro, 0, 1)`, `nz = sqrt(1 - rn^2)`, Lambert term `lam = clamp(-1.1*lx - 1.3*ly + 0.52*nz, 0, 1)` (light from upper-left), factor `mix(1, 0.22 + 1.05*lam, s)`. **Ring:** ring coordinate `t = clamp((dist - ri)/max(ro - ri, 0.0001), 0, 1)`, rounded profile `prof = 1 - abs(2t - 1)`, radial light term `dir = clamp((-0.64*lx - 0.77*ly)/max(0.5*dist, 0.0001), -1, 1)`, factor `mix(1, clamp(0.35 + 0.55*prof + 0.25*dir*prof, 0.1, 1.25), s)`. Shading scales premultiplied cell RGB; cell alpha is unchanged.
- **Background and compositing:** premultiplied dot `(cellRGB * factor * cov, cellA * cov)`. If **Fill Background** is off, gaps are transparent (0,0,0,0). If on, gaps add `BGColor.rgb * BGColor.a * (1 - cov)` and `BGColor.a * (1 - cov)` alpha. Composite RGB is clamped to composite alpha.
- **Blend w/Original:** premultiplied `mix(dotResult, source, Blend/100)`; 100 = original.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `dimension_factor` | float | 16 px | 1..128 | Pixels | Block/circle size and sampling coarseness. |
| `outer_radius` | float | 30 % | 0..95 | Pixels | Increasing decreases the circle size. |
| `inner_radius` | float | 0 % | 0..100 | Pixels | Ring hole radius relative to outer radius. |
| `shading_type` | enum | Spherical | Spherical, Ring | Shading | Lighting profile. |
| `shading` | float | 0 % | 0..100 | Shading | 3D shading amount; 0 = no shading. |
| `fill_background` | bool | false | — | Background | Fill gaps with BG Color instead of transparency. |
| `bg_color` | color | #000000 | color | Background | Gap fill color (alpha = opacity). |
| `blend_original` | float | 0 % | 0..100 | Mix | 0 = dot result, 100 = original. |

## Presets

| Preset | Description |
| --- | --- |
| `led_matrix` | Spherical LED dots, 12 px grid, transparent gaps. |
| `porous_rings` | Thick rings with strong ring shading, 18 px grid. |
| `classic_halftone` | Light spherical shading on an 8 px grid. |
| `bold_circles_dark_bg` | Large 32 px circles over dark navy filled gaps. |
| `fine_led_dots` | Fine 4 px LED dots with mild shading. |
| `ring_overlay_blend` | Fine heavily shaded rings lightly blended with the original. |
| `white_portholes` | Large punched rings with white filled gaps. |

## Clean-room definition, limits and approximations

- **Defaults/ranges:** chosen here (not published by Rowbyte): 16 px blocks, Outer Radius 30%, Inner Radius 0%, Spherical shading with Shading 0% (documented "no shading by default"), Fill Background off, BG Color #000000, Blend 0%.
- **Approximations:** blocks are square in pixel space (no aspect correction); circle/ring coverage uses a 0.75 px analytic smooth edge instead of multisampling; shading is a compact analytic Lambert dome or radial torus profile, not physically based lighting; shading scales RGB only. No shadow casting, bevel, or motion blur.
- **Not implemented:** vendor registration/watermark and undocumented controls/presets. **Fidelity:** clean-room approximation, not pixel-identical to Rowbyte.
- **Performance / fuel:** single shader, no passes/loops. Exactly 4 nearest source taps (cell center R, G, B, alpha). Pure analytic coverage, 2 smoothsteps and optional shading (sqrt plus arithmetic); Fill Background adds a few clamps. Output RGBA8 source-sized. Budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`; no CLI renders were run in this wave.
- **Determinism:** stateless, deterministic pure function of pixel and parameters.
