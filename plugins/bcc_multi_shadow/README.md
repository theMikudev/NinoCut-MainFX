# BCC Multi-Shadow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_multi_shadow` — a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Multi-Shadow** (BCC Stylize), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented effect composites three or more independent drop shadows under a source image. Controls cover source-edge matte generation (Shadows From Channel, Cartoon Thickness, Edge Pre Blur, Edge Post Blur, Cartoon Threshold, Edge Intensity), master shadow controls (Master Distance, Master Intensity, Master Angle, Master Softness, Blur Quality, Master Gamma, Shadow Noise On), shadow-noise controls (Noise Master Intensity, Noise Density, Noise Blur, Seed, Auto Animate), source compositing (Source Opacity, Source Apply Mode, Source Apply Mix) and three independent shadow groups with per-shadow on/off, distance, intensity, angle, color, softness, gamma, noise and (for Shadows 1 and 2) apply mode/mix.

### Clean-room model

**Source matte passes** (5 passes, all rgba32f, stored in R):

1. **`ms_pre_h`**: extracts the base matte from the source channel selected by Shadows From Channel: Alpha = source alpha; Luma = un-premultiplied Rec.709 luma `0.2126R + 0.7152G + 0.0722B`. Edge Pre Blur > 0 applies a 3-tap `[0.25, 0.50, 0.25]` horizontal average at offset `edge_pre_blur` pixels (nearest clamped samples); 0 early-outs to one center read.
2. **`ms_pre_v`**: vertical 3-tap `[0.25, 0.50, 0.25]` pass at the same offset; 0 early-outs to a center copy. Together these approximate the documented edge-only pre blur.
3. **`ms_edge`**:
   - `Alpha` / `Luma`: pass the prepared matte through unchanged.
   - `Alpha Edges` / `Luma Edges`: compute a 4-neighbour central-difference gradient `raw = clamp(hypot((R-L)/2, (D-U)/2) * 2, 0, 1)` so a hard 0→1 step reaches 1; `edge = clamp(raw * edge_intensity/50, 0, 1)`.
   - `Alpha Cartoon Edges` / `Luma Cartoon Edges`: `gain = cartoon_thickness/50`, `value = raw*gain`, `edge = smoothstep(max(cartoon_threshold-0.08, 0), cartoon_threshold+0.08, value)`; gain 0 gives no edges. Thickness scales gradient strength and the soft threshold band rather than performing morphological dilation, which is a clean-room approximation of "thickness and intensity of edges".
4. **`ms_edge_h`** / **`ms_edge_v`**: separable 5-tap binomial `[1,4,6,4,1]/16` Edge Post Blur on the edge matte with spacing `edge_post_blur/2` pixels; 0 early-outs to a center copy. This prepares the shadow cast matte in `ms_edge_v`.

**Final shader**:

5. **Backdrop**: starts transparent `(0,0,0,0)`. If no shadow is enabled, Source Opacity is 100% and Source Apply Mode is Normal (or Source Apply Mix is 0), the shader early-outs and leaves the premultiplied source untouched.
6. **Per-shadow matte**: each enabled shadow samples the prepared matte at the shifted coordinates `(-dx, -dy)`, where `effective angle = master_angle + shadowN_angle` (radians, 0° right, 90° down) and `effective distance = master_distance + shadowN_distance`, so the shadow appears on the opposite side of the source.
   - `effective softness = master_softness + shadowN_softness`. At 0: a single bilinear tap.
   - Otherwise tap radius `r = softness/2`. **Blur Quality** selects the compact kernel table:
     - Pyramid: 5-tap cross, center 0.36, axial 0.16.
     - Pyramid Smoother: 5-tap cross, center 0.28, axial 0.18.
     - Gaussian Low: 5-tap cross, center 0.50, axial 0.125.
     - Gaussian Medium: 9-tap (center 0.25, axial 0.125, diagonal 0.0625).
     - Gaussian High: 9-tap (0.32, 0.11, 0.06).
     - Gaussian Higher: 9-tap (0.14, 0.15, 0.065).
     - Gaussian Highest: 9-tap (0.08, 0.16, 0.07).
     - All weights sum to 1.0; 9-tap kernels add four diagonal taps at (±r, ±r). These are fuel-bounded approximations of the documented seven blur qualities, not full multi-pass Gaussians.
7. **Shadow noise**: when Shadow Noise On is true and Noise Master Intensity/Density are non-zero, one global signed noise field is computed per pixel: a gate hash `hash3(x*0.731+..., y*0.917+..., seed_eff)` below `noise_density/100` admits noise; `seed_eff = seed*0.137 + (auto_animate ? frame*37 : 0)`. With Noise Blur 0 the field is one signed hash; otherwise a compact 5-tap cross average (center 0.36, axial 0.16) at radius `noise_blur/4` pixels. Each shadow adds `noise_field * shadowN_noise/100 * noise_master_intensity/100` to its sampled matte, clamped to 0..1. This modulates the shadow's opacity/coverage; noise is zero when off, keeping the default path hash-free.
8. **Shadow shaping**: `effective gamma = clamp(master_gamma + shadowN_gamma - 1.0, 0.1, 4.0)` (matches the documented example: both 1.0 gives 1.0). `opacity = pow(clamp(matte + noise, 0, 1), effective_gamma) * clamp(master_intensity/100 * shadowN_intensity/100 * color_alpha, 0, 1)`. Shadow color RGB is used straight and premultiplied by this opacity for compositing.
9. **Compositing order** (bottom to top): **Shadow 3 → Shadow 2 → Shadow 1 → Source**. Shadows 1 and 2 include Apply Mode and Apply Mix as documented. For a layer with color `L` and opacity `a` over a premultiplied backdrop `D` (alpha `Da`), the backdrop is un-premultiplied to straight `B`; layer color becomes `mix(L, blend(B, L, mode), apply_mix/100)` (Normal = `L`), then source-over: `D' = layer_color * a + D * (1-a)`, `Da' = a + Da*(1-a)`. Shadow 3 is composited Normal from transparent.
10. **Source compositing**: source straight RGB and alpha `a*source_opacity/100` are composited over the stack with the same rule using Source Apply Mode and Source Apply Mix; Normal gives standard source-over. At defaults (opaque source, Normal, mix 0) the source sits unchanged over the shadow stack. Output is premultiplied RGBA8, clamped, source dimensions; shadows are clipped by the same-size frame.

**Clean-room approximations**: The 12 available Apply Modes (Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference, Exclusion, Color Dodge) are a fuel-friendly subset of common compositing modes; the docs do not enumerate the vendor list in the research notes. Edge detection uses a 4-neighbour central gradient (not Sobel), cartoon thickness is gradient-gain based, gamma combines additively with a -1 offset, shadow apply modes blend the layer color against the backdrop straight color, and blur qualities are compact 5/9-tap kernels. Shared Continuum controls (GPU Rendering, PixelChooser/Mocha, Compare Mode, Beat Reactor) are not implemented.

## Parameters

### Source Edges Group

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadows_from | enum | "Alpha" | Alpha, Luma, Alpha Edges, Luma Edges, Alpha Cartoon Edges, Luma Cartoon Edges | Shadow matte source. |
| cartoon_thickness | float | 50 | 0..100 % | Cartoon modes: gradient gain = value/50; 0 = no edges, 100 = 2x. |
| edge_pre_blur | float | 0 | 0..100 px | 3-tap horizontal+vertical blur before edge detection; 0 = copy. |
| edge_post_blur | float | 0 | 0..100 px | 5-tap binomial blur of edge matte before shadows; 0 = copy. |
| cartoon_threshold | float | 0.2 | 0..1 | Cartoon modes: threshold with smoothstep half-width 0.08. |
| edge_intensity | float | 50 | 0..100 % | Edge modes: gradient multiplier value/50. |

### Master Controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| master_distance | float | 0 | 0..500 px | Added to every shadow distance. |
| master_intensity | float | 100 | 0..100 % | Scales every shadow opacity. |
| master_angle | float | 0 | -360..360° | Added to every shadow angle. |
| master_softness | float | 0 | 0..100 px | Added to every shadow softness. |
| blur_quality | enum | "Gaussian Low" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Compact 5/9-tap softness kernel table. |
| master_gamma | float | 1 | 0.1..4 | Added to shadow gamma with -1 offset. |
| shadow_noise_on | bool | false | - | Enables procedural shadow noise. |

### Shadow Noise Group

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| noise_master_intensity | float | 50 | 0..100 % | Scales noise for all shadows. |
| noise_density | float | 100 | 0..100 % | Percentage of pixels admitted by the noise gate. |
| noise_blur | float | 0 | 0..100 px | 5-tap cross blur radius = value/4. |
| seed | int | 1 | 0..100000 | Noise seed. |
| auto_animate | bool | false | - | Adds frame*37 to the seed for changing noise. |

### Source

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| source_opacity | float | 100 | 0..100 % | Alpha multiplier for the source layer. |
| source_apply_mode | enum | "Normal" | Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference, Exclusion, Color Dodge | Blend of source color with shadow stack. |
| source_apply_mix | float | 0 | 0..100 % | 0 = Normal, 100 = full apply mode. |

### Shadow 1 (defaults shown; Shadow 2 differs in defaults where noted)

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadow1_on | bool | true | - | Enable Shadow 1 (top shadow). |
| shadow1_distance | float | 10 | 0..500 px | Added to Master Distance. |
| shadow1_intensity | float | 60 | 0..100 % | Shadow 1 opacity. |
| shadow1_angle | float | 135 | -360..360° | Added to Master Angle. |
| shadow1_color | color | "#000000" | - | Shadow color; optional alpha scales opacity. |
| shadow1_softness | float | 6 | 0..100 px | Added to Master Softness. |
| shadow1_gamma | float | 1 | 0.1..4 | Combined with Master Gamma. |
| shadow1_noise | float | 50 | 0..100 % | Shadow 1 share of the noise field. |
| shadow1_apply_mode | enum | "Normal" | 12 Apply Modes (see Source) | How Shadow 1 color blends over lower shadows. |
| shadow1_apply_mix | float | 0 | 0..100 % | 0 = Normal layer color, 100 = full mode. |

### Shadow 2

Same ten controls as Shadow 1, with defaults: `shadow2_on=true`, `shadow2_distance=22`, `shadow2_intensity=42`, `shadow2_angle=120`, `shadow2_color="#1b2a4a"`, `shadow2_softness=12`, `shadow2_gamma=1`, `shadow2_noise=50`, `shadow2_apply_mode="Normal"`, `shadow2_apply_mix=0`.

### Shadow 3 (bottom layer)

Same first eight controls as Shadow 1, with defaults: `shadow3_on=true`, `shadow3_distance=36`, `shadow3_intensity=30`, `shadow3_angle=105`, `shadow3_color="#4a2038"`, `shadow3_softness=20`, `shadow3_gamma=1`, `shadow3_noise=40`. Shadow 3 has no apply mode/mix because it is composited Normal onto the transparent backdrop.

### Inputs

None. The effect uses only the implicit `source` input.

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_triple | Default triple shadow. | black 60% / navy 42% / plum 30%, distances 10/22/36, Gaussian Low |
| soft_title | Wide soft title shadows. | master softness 8, Gaussian High, distances 8/18/30, intensities 55/40/30 |
| hard_graphic | Hard Pyramid shadows at three angles. | Pyramid, softness 0, angles 45/90/135, intensities 80/70/60 |
| neon_glow | Colored glow stack with apply modes. | cyan Screen 100, magenta Add 100, violet base, Gaussian Medium |
| long_shadows | Long shared master-distance shadows. | master distance 12, angles 150/160/170, Gaussian Medium |
| cartoon_edges | Luma cartoon edges cast colored shadows. | Luma Cartoon Edges, thickness 75, threshold 0.16, pre 2/post 4, mixed apply modes |
| noisy_shadows | Animated, blurred shadow noise. | noise on, intensity 65, density 45, blur 1.5, seed 17, auto animate |
| alpha_edges | Gradients of source alpha cast three shadows. | Alpha Edges, edge intensity 75, pre 1/post 3, Pyramid |

## Fuel budget and verified limits

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Five passes plus shader: `ms_pre_h` uses 1 center read (or 3 for Luma/Alpha pre-blur taps when `edge_pre_blur > 0`; Luma taps fetch RGBA to un-premultiply); `ms_pre_v` 1 or 3 pass reads; `ms_edge` 1 read in Alpha/Luma mode or 5 reads in any edge mode; `ms_edge_h`/`ms_edge_v` 1 center read when `edge_post_blur = 0` or 5 pass reads each when active. Final shader: identity early-out when all shadows are off and source is plain; otherwise each enabled shadow costs 1 pass read at softness 0, 5 in Pyramid/Pyramid Smoother/Gaussian Low, or 9 in Gaussian Medium..Highest (3 bilinear channel taps per shadow pixel max = 27 pass reads). Shadow noise adds 0 hash calls when off/zero, 2 hashes per pixel with Noise Blur 0, or 6 hashes with Noise Blur > 0 (one gate + 5-tap cross). No loops, buffers, state or extra inputs. Build validation with SDK 1.8.0 `Build.exe --check` and build passes; rendering validation is performed by the suite harness.
