# BCC+ Light Leaks Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_light_leaks_dissolve` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Light Leaks Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md` plus the suite's own transition conventions. No third-party code, binaries, textures or presets were used.

## Behavior

Clean-room BCC+ Light Leaks Dissolve transition: an automatically animated procedural light-leak map with four shape-masked generators, gradient colors, FBM texture, glow halo and flicker conceals the dissolve between source and to.

Transition contract: implicit `source` is the outgoing clip, required `--effect-input to=<image>` is the incoming clip, output is `rgba8` at source dimensions. `completion` 0..100 drives the transition; exact 0 returns the untouched source and exact 100 returns `to` through early-outs before any effect math runs. Internal sampling of `to` and internal taps are nearest-neighbour (`filter = 0`).

### Pipeline

- Animation tuning: `ease_in`, `ease_mid`, `ease_out` shape the transition curve `u` and the bell envelope `env = (4u(1-u))^(1+ease_mid)`; `dissolve_duration` compresses or stretches the underlying dissolve mix `d` around the midpoint.
- Underlying dissolve: `source` and nearest-sampled `to` are mixed per channel by `d` (alpha included) before any leak is applied.
- Geometry Group: pixel coordinates are translated to `position`, normalized by the short side, divided by `scale_master * scale_x/scale_y`, and rotated by `rotation` into combined leak-map space.
- Generator Groups: a fixed 4-iteration loop evaluates generators 1-4. Each enabled generator places itself from `random_seed` hashes, applies an Ellipse (closed radial falloff) or Parabola (open conic region) shape, rotates around the master position by `generator_rotation`, and modulates an FBM texture (`texture_frequency`, `texture_aspect`, `texture_amplitude`, `texture_offset`, `texture_detail`, evolving with `texture_mutation_rate`). A smoothstep threshold (`genN_threshold`, edge width from `blur_master`) shapes the leak, and its color is sampled from the Start/Mid/End gradient at `mid_color_position`.
- Stylize Group: `glow_intensity`, `glow_radius` and `glow_threshold` add an analytic halo boost to shaped leak regions; `leak_hue`/`leak_saturation` recolor the leak only; `flicker_amount`, `flicker_speed` and `flicker_randomness` modulate exposure over time; `opacity`, `exposure` and the automatic `env` envelope scale the final leak intensity.
- Blend: the leak is composited over the premultiplied dissolve using `blend_mode` (Screen, Add, Normal, Lighten, Overlay, Soft Light), mixed with the Normal 'leak over base' result by `blend_mix`. `use_source_alpha` keeps the blended alpha; otherwise leak presence expands alpha.
- Color Correct Group + Mix with Original: hue (luma-preserving matrix), saturation, RGB gains, temperature, cyan/magenta, brightness, contrast and gamma are applied to the straight composite; `mix_with_original` blends back toward the untouched underlying dissolve.

### Clean-room approximations and limitations

- The official BCC+ Light Leaks Dissolve page lists 66 controls across 5 groups with no published defaults, ranges, formulas or presets. This clean-room plugin declares 64 parameters, including `completion`, `leak_hue`/`leak_saturation` (stylize leak-only recoloring kept separate from the Color Correct hue/saturation) and `blend_mix`. Omitted documented controls: Blur X, Blur Y, View Shape, Shape Width, Shape Height, Fade, per-generator Position/Rotation/Scale Master/Scale X/Scale Y/Blur sliders (placement, size and rotation are consolidated into `random_seed`, `generator_scale` and `generator_rotation`), and the host controls OSC Enable, View Ease Curve and GPU Rendering.
- Blur Master is an analytic threshold-edge softness (smoothstep width), not a spatial blur kernel; the glow is an analytic halo multiplier rather than a multi-pass blurred glow buffer.
- Generators are flat 2D procedural shapes with hash placement on the transformed leak map; generator 4's `gen4_shape` is honored, and generator 2 defaults to Parabola. Generators do not have individual position/rotation sliders, so placement is deterministic from `random_seed` and `generator_scale` rather than user-positioned.
- Blend modes Overlay/Soft Light/Normal/Lighten/Add/Screen are clean-room formulas; `blend_mix` blends the selected mode result with the Normal leak-over-base composite.
- All defaults, ranges and color choices are original clean-room values; the 3-stop gradient ramp, texture frequency scaling, flicker curve and Color Correct order (gains/temperature -> saturation -> hue -> brightness/contrast -> gamma) are MainFX choices.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 % | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter from 0 to 100 to run the transition. Exact 0/100 return source/to through early-outs. |
| `position` | vec2 | [0.5, 0.5] | normalized XY pair | Geometry Group | Normalized XY location of the combined leak map; moves every generator together. |
| `rotation` | float | 0 | -180..180 degrees | Geometry Group | Rotates the combined leak map around Position. |
| `scale_master` | float | 1 | 0.1..4 x | Geometry Group | Uniform scale of the combined leak map around Position. |
| `scale_x` | float | 1 | 0.1..4 x | Geometry Group | Horizontal stretch of the combined leak map. |
| `scale_y` | float | 1 | 0.1..4 x | Geometry Group | Vertical stretch of the combined leak map. |
| `opacity` | float | 85 | 0..100 % | Stylize Group | Overall opacity of the combined leak map applied over the transition. |
| `exposure` | float | 110 | 0..400 % | Stylize Group | Light exposure of the leak map; scales both opacity and color brightness. |
| `leak_hue` | float | 0 | -180..180 degrees | Stylize Group | Hue rotation applied to the combined leak map colors only. |
| `leak_saturation` | float | 100 | 0..200 % | Stylize Group | Saturation of the combined leak map only (100 = neutral). |
| `blur_master` | float | 25 | 0..100 % | Stylize Group | Analytic edge softness of the leak threshold transition (implemented as a wider smoothstep edge, not a spatial blur kernel). |
| `glow_intensity` | float | 45 | 0..300 % | Stylize Group | Intensity of the analytic glow halo added to bright leak regions. |
| `glow_radius` | float | 35 | 0..100 % | Stylize Group | Spread radius of the glow halo around leak regions (higher = tighter). |
| `glow_threshold` | float | 45 | 0..100 % | Stylize Group | Leak luminance above which the glow halo contributes (100 disables glow). |
| `flicker_amount` | float | 12 | 0..100 % | Stylize Group | Depth of automatic exposure flicker added to the leak intensity. |
| `flicker_speed` | float | 2.5 | 0..20 x | Stylize Group | Speed of the exposure flicker. |
| `flicker_randomness` | float | 50 | 0..100 % | Stylize Group | Blends steady wave flicker (0) toward hash-random flicker (100). |
| `texture_mutation_rate` | float | 0.8 | 0..10 x | Stylize Group | Rate at which the procedural leak texture evolves over the transition. |
| `random_seed` | float | 23 | 0..999 seed | Stylize Group | Seed for generator placement and texture shapes. |
| `use_source_alpha` | bool | false | - | Stylize Group | When true the blended source/to alpha is kept; when false leak presence expands alpha. |
| `blend_mode` | enum | Screen | Screen / Add / Normal / Lighten / Overlay / Soft Light | Stylize Group | How the leak map is blended over the underlying dissolve. |
| `blend_mix` | float | 100 | 0..100 % | Stylize Group | Blends the selected Blend Mode back toward Normal (100 = full selected mode). |
| `gen1_enable` | bool | true | - | Generator Groups | Enables leak generator 1. |
| `gen2_enable` | bool | true | - | Generator Groups | Enables leak generator 2. |
| `gen3_enable` | bool | false | - | Generator Groups | Enables leak generator 3. |
| `gen4_enable` | bool | false | - | Generator Groups | Enables leak generator 4. |
| `gen1_shape` | enum | Ellipse | None / Ellipse / Parabola | Generator Groups | Shape mask applied to generator 1. |
| `gen2_shape` | enum | Parabola | None / Ellipse / Parabola | Generator Groups | Shape mask applied to generator 2. |
| `gen3_shape` | enum | Ellipse | None / Ellipse / Parabola | Generator Groups | Shape mask applied to generator 3. |
| `gen4_shape` | enum | Ellipse | None / Ellipse / Parabola | Generator Groups | Shape mask applied to generator 4. |
| `gen1_opacity` | float | 110 | 0..200 % | Generator Groups | Peak opacity of generator 1. |
| `gen2_opacity` | float | 95 | 0..200 % | Generator Groups | Peak opacity of generator 2. |
| `gen3_opacity` | float | 85 | 0..200 % | Generator Groups | Peak opacity of generator 3. |
| `gen4_opacity` | float | 85 | 0..200 % | Generator Groups | Peak opacity of generator 4. |
| `gen1_threshold` | float | 30 | 0..100 % | Generator Groups | Cutoff intensity where generator 1 turns transparent (100 = no leak). |
| `gen2_threshold` | float | 34 | 0..100 % | Generator Groups | Cutoff intensity where generator 2 turns transparent (100 = no leak). |
| `gen3_threshold` | float | 30 | 0..100 % | Generator Groups | Cutoff intensity where generator 3 turns transparent (100 = no leak). |
| `gen4_threshold` | float | 30 | 0..100 % | Generator Groups | Cutoff intensity where generator 4 turns transparent (100 = no leak). |
| `start_color` | color | #1a0602 | - | Generator Groups | Color of the darker regions of the leak gradient. |
| `mid_color` | color | #ff5a1e | - | Generator Groups | Color of the mid-tone regions of the leak gradient. |
| `end_color` | color | #fff1c4 | - | Generator Groups | Color of the brighter regions of the leak gradient. |
| `mid_color_position` | float | 50 | 0..100 % | Generator Groups | Shifts the relative spacing of the leak color gradient. |
| `generator_scale` | float | 1 | 0.1..4 x | Generator Groups | Scale of individual generator leak maps. |
| `generator_rotation` | float | 0 | -180..180 degrees | Generator Groups | Rotates individual generator maps around the master position. |
| `texture_amplitude` | float | 100 | 0..200 % | Generator Groups | Contrast of the raw procedural texture map (100 = neutral). |
| `texture_offset` | float | 0 | -100..100 % | Generator Groups | Offsets the raw texture level to move more or less of it into the threshold. |
| `texture_frequency` | float | 12 | 1..100 scale | Generator Groups | Spatial frequency of the procedural texture pattern. |
| `texture_aspect` | float | 1 | 0.25..4 x | Generator Groups | Stretches the texture pattern horizontally (above 1) or vertically (below 1). |
| `texture_detail` | float | 4 | 1..8 octaves | Generator Groups | Number of FBM octaves in the texture pattern (integral values 1..8). |
| `hue` | float | 0 | -180..180 degrees | Color Correct Group | Overall hue rotation of the transition in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..400 % | Color Correct Group | Overall color saturation (100 = neutral, 0 = grayscale). |
| `brightness` | float | 0 | -100..100 % | Color Correct Group | Additive brightness offset (0 = neutral). |
| `contrast` | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4 | Color Correct Group | Gamma applied as pow(x, 1/gamma) (1 = neutral). |
| `temperature` | float | 0 | -100..100 % | Color Correct Group | Color temperature: negative cools toward blue, positive warms toward orange. |
| `cyan_magenta` | float | 0 | -100..100 % | Color Correct Group | Cyan/magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 % | Color Correct Group | Red channel gain in percent (100 = neutral). |
| `green` | float | 100 | 0..400 % | Color Correct Group | Green channel gain in percent (100 = neutral). |
| `blue` | float | 100 | 0..400 % | Color Correct Group | Blue channel gain in percent (100 = neutral). |
| `mix_with_original` | float | 0 | 0..100 % | Color Correct Group | Shared Mix with Original: blends the graded result back toward the plain dissolve (0 = fully processed, 100 = original dissolve). |
| `ease_in` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the start of the transition. |
| `ease_mid` | float | 0 | 0..100 % | Animation Tuning group | Shapes the rate of change during the middle of the transition. |
| `ease_out` | float | 0 | 0..100 % | Animation Tuning group | Shapes how quickly the effect advances at the end of the transition. |
| `dissolve_duration` | float | 100 | 0..100 % | Animation Tuning group | Timing of the underlying dissolve relative to the effect; lower values concentrate the dissolve around the midpoint (100 = same timing as completion). |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied): outgoing / from clip.
- `to` (role `image`, required): incoming / reveal clip, supplied with `--effect-input to=<image>`.
- Output: `rgba8`, dimensions `same` as source; alpha follows the blended clips (premultiplied).

## Presets

- `warm_film_burn`: Classic warm orange-to-cream film burn at mid-transition. (`completion=50, gen1_enable=true, gen2_enable=true, gen3_enable=false, gen4_enable=false, start_color="#1a0602", mid_color="#ff5a1e", end_color="#fff1c4", exposure=125, texture_frequency=14, glow_intensity=60, flicker_amount=18, blend_mode="Screen", opacity=88`)
- `cool_edge_leak`: Blue-and-white elliptical and parabolic leak pushed toward the frame edge. (`completion=50, position=[0.15,0.45], rotation=-25, gen1_shape="Ellipse", gen2_enable=false, gen3_enable=true, gen3_shape="Parabola", start_color="#020a1a", mid_color="#2a7cff", end_color="#e8f6ff", exposure=120, leak_saturation=115, blend_mode="Screen"`)
- `double_generator_gold`: Three active generators in warm gold with an Add/Screen blend mix. (`completion=50, gen1_enable=true, gen2_enable=true, gen3_enable=true, gen1_opacity=120, gen2_opacity=110, gen3_opacity=90, mid_color="#ffb02e", end_color="#fff8dc", blend_mode="Add", blend_mix=55, glow_intensity=75, texture_frequency=18`)
- `overlay_vintage`: Vintage amber leak with Overlay blend and softer saturation. (`completion=55, blend_mode="Overlay", blend_mix=80, start_color="#200a04", mid_color="#c97a3a", end_color="#ffe9c2", opacity=70, leak_saturation=80, gen4_enable=true, gen4_shape="Ellipse", gen4_threshold=40`)
- `quick_flicker_flash`: High-exposure additive flash with fast random flicker and mid-emphasis easing. (`completion=42, flicker_amount=65, flicker_speed=9, flicker_randomness=85, exposure=180, opacity=95, glow_intensity=90, blend_mode="Add", ease_mid=35`)
- `soft_parabola`: Soft, low-opacity parabolic leak with wide analytic edge softness. (`completion=50, position=[0.5,0.42], opacity=60, exposure=90, glow_intensity=35, blur_master=60, gen1_shape="Parabola", gen2_enable=false`)
- `full`: Fully transitioned: exact completion 100 returns the incoming image. (`completion=100`)

## Fuel and determinism

- Single pass, no internal buffers or pass reads. Endpoints (completion <= 0 / >= 1) skip all work.
- In the active path: 4 bounded generator iterations (disabled/zero-opacity generators are skipped), one FBM call per active generator (octaves clamped 1..8, default 4), plus 2 nearest reads for the underlying dissolve (source local + `to`). No spatial blur loops and no per-light gather loops.
- Worst case is one pixel-independent bounded evaluation per pixel well inside the SDK 1.8.0 per-pixel-scaled fuel budget; lowering `texture_detail` reduces FBM cost.
- All randomness comes from explicit `hash1/hash2/noise2/fbm2` seeds plus `time`/`frame`; there is no ambient clock. Endpoints skip the entire effect path.

## Build (SDK 1.8.0)

```powershell
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_light_leaks_dissolve' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_light_leaks_dissolve' --out 'D:\fx\ninocut-fx-test\wave17\bcc_light_leaks_dissolve\plugin.wasm' --no-package --json
```


