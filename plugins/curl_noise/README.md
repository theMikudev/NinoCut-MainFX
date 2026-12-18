# Curl Noise

NinoCut MainFX effect `com.themikudev.mainfx.curl_noise`, ported from After Effects 27.0.1 Noise & Grain -> Curl Noise (catalog `fx-native-curl-noise`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Curl Noise generates smooth animated 2D noise with a fluid, organic character resembling smoke, flowing water or swirling ink. The noise field is **curled**: its gradient is rotated 90 degrees so vectors always flow tangentially, and a flow-coherence pass turns that vector field into elongated flow lines. NinoCut implements the documented pipeline as three deterministic stages on DSL v3 passes:

1. **`cn_field` pass (scalar field Φ):** builds a 0..1 scalar field from internal fractal noise (`Input Noise = Internal`) or from the luminance of the layer (`This Layer`) or optional `other_layer` input (`Other Layer`).
2. **`cn_curl` pass (curl vectors):** computes the central-difference gradient of Φ at +-1 px: `gx = (Φ(x+1,y)-Φ(x-1,y))/2`, `gy = (Φ(x,y+1)-Φ(x,y-1))/2`, then curl `(vx, vy) = (gy, -gx) * 40` scaled by Vertical Bias: `vx *= 2*(1-bias)`, `vy *= 2*bias` (bias = vertical_bias/100: 0 -> horizontal flow only, 50 -> both equally, 100 -> vertical only). The pass stores `(vx, vy, Φ, |v|)`.
3. **`shader` (views and streamlines):** selects Input Noise, Curl Generation or Final Render, applies Contrast/Brightness and Clip HDR Results, and writes the chosen Channel.

## Input Noise modes

- **Internal (default):** The transformed layer coordinate `(lx, ly)` first applies Transform: `q = (x - W/2 - offsetX*W, y - H/2 - offsetY*H)`, rotated by `Rotation + Evolution` (counterclockwise on screen), divided by the scale (`Scale` percent, or `Scale Width`/`Scale Height` when Uniform Scaling is off) and re-centered so 100% maps the layer 1:1. Noise coordinates are `(u0, v0) = ((lx - W/2)/100, (ly - H/2)/100)` (one 100 px noise cell at 100%).
  - **Swirl:** radial twist `(u1, v1)` rotates `(u0, v0)` by `radians(swirl) * r/(r+2)` where `r = hypot(u0, v0)`.
  - **Density:** `(u2, v2) = (u1, v1) * (1 + (density/100)*1.5/(1+r))`; positive density packs finer features toward the center, negative spreads them outward.
  - **Speed / Direction:** static drift `(time * input_speed * 0.02) * (cos(dir), sin(dir))` is added to the coordinates.
  - **Turbulence Speed / Noise Speed:** the internal fractal is evaluated in 3D as hash value noise `vn(u, v, z, seed)` (`hash3` at the eight integer cell corners, smoothstep fade, mean 0.5): single octave `vn(u3, v3, z0, 11)` with `z0 = time*turbulence_speed*0.12 + 3`, and 3-octave detail `(0.5*vn(u3,v3,z1,11) + 0.25*vn(2u3+17.3, 2v3+9.1, z1, 42) + 0.125*vn(4u3+5.7, 4v3+23.9, z1, 73)) / 0.875` with `z1 = z0 + time*noise_speed*0.25`. **Smoothness** s = smoothness/100 mixes them: `Φ = mix(single, detail, 1 - s)` (100% smooth single octave, 0% detailed).
- **This Layer:** samples the source layer luminance (straight RGB Rec.709 = 0.2126 R + 0.7152 G + 0.0722 B, premultiplied RGB divided by alpha). With **Mirror at Edge on**, sampling uses mirrored repeat wrapping (seamless tiling). With it off, sampling clamps to the layer edge and the luminance fades toward neutral 0.5 across a border band `D = clamp(0.06*min(W,H), 2, 64)` px: `fade = smoothstep(0,D,lx)*smoothstep(0,D,W-1-lx)*smoothstep(0,D,ly)*smoothstep(0,D,H-1-ly); Φ = mix(0.5, lum, fade)`, so curl dies out naturally toward the edges. **Softness** blurs the field with a 5-tap cross (center + +-radius on x and y) where `radius = (softness/100)*0.05*min(W,H)` px, evaluated in transformed sample coordinates. Speed, Direction, Swirl, Density and Smoothness are Internal-only.
- **Other Layer:** samples the optional `other_layer` image input (supply with `--effect-input other_layer=<image>`) at transformed layer coordinates with bilinear filtering. NinoCut cannot read extra-input dimensions, so the input is assumed to share the layer dimensions and is sampled 1:1 in its native pixel space. **Source Mapping Fill** clamps sampling at the edges so the input fills the transformed region; **Center** samples inside `[0, W-1] x [0, H-1]` and treats coordinates outside those bounds as neutral mid-gray 0.5 (no gradient, so no curl). Softness applies the same 5-tap cross as This Layer. If the input is not supplied it samples as black (Φ = 0, no curl).

## Curl field

The scalar field gradient is computed with 1 px central differences and rotated into the divergence-free curl direction: `v = 40 * (dΦ/dy, -dΦ/dx)` (the factor 40 brings typical gradients to O(1) magnitudes for display and streamline stepping). Vertical Bias then scales `vx` by `2*(1-bias)` and `vy` by `2*bias`. Because curl is perpendicular to the gradient, flow lines follow contours of Φ (tangential flow) and the field is divergence-free.

## Views and Final Render flow coherence

- **Input Noise** (view index 0): displays Φ as grayscale (with Contrast/Brightness and Clip HDR Results).
- **Curl Generation** (view index 1): displays the raw vector field as RGB: `R = 0.5 + 0.5*(vx/|v|)*clamp(|v|,0,1)`, `G = 0.5 + 0.5*(vy/|v|)*clamp(|v|,0,1)`, `B = clamp(|v|,0,1)`; Contrast/Brightness are not applied to this diagnostic view.
- **Final Render** (view index 2, default): streamline integration from the current pixel:
  1. `n = clamp(round(sample_count), 3, 8)` (Sample Count is documented 3..24; NinoCut caps it at 8 steps per direction for the fuel budget) and step length `h = sample_radius * 0.25` px.
  2. Forward and backward cursors start at offset (0,0). For each of `n` iterations each cursor reads the curl vector from `cn_curl` at its offset (bilinear), normalizes it, advances by `h` along the flow (backward moves against the flow), and samples Φ from `cn_field` at the new offset. That yields `2n` field samples; `line` is their mean. With Sample Radius 0 the cursors never move, so `line = Φ(center)`: soft noise without flow lines.
  3. **Flow Softness** s: `val = mix(0.5*Φ_center + 0.5*line, line, s)` - low values keep the diffuse soft noise, high values favor the crisp streamline average so bright flow lines stand out against darker surroundings.
  4. **Flow Falloff** f: `mod = clamp(0.5*Φ_center + 0.5*clamp(|v_center|,0,1), 0, 1)`; `val *= mix(1, 0.25 + 1.5*mod, f)` - 0 gives uniform flow lines, higher values brighten some areas and fade others.
  5. **Edge Definition** e: `val = clamp(val,0,1)^mix(1, 2.5, e) * mix(1, 1.8, e)` - low values feather the lines, high values push toward sharp bright distinct strands.
  6. **Output adjustment:** `val = (val - 0.5)*(contrast/100) + 0.5 + brightness/100`. If Clip HDR Results is on, `val` is clamped to 0..1.

## Channel output

**RGB** writes the full view color (grayscale for Input Noise / Final Render, direction color for Curl Generation) with alpha 1. **Red**, **Green**, **Blue** write only the respective component of the view (0 elsewhere) with alpha 1. **Alpha** writes the scalar intensity (Φ for Input Noise, vector magnitude display for Curl Generation, final flow value for Final Render) into alpha with RGB 0. Output is RGBA8, so values are quantized to 0..1 at the end.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_noise | enum | "Internal" | Internal, This Layer, Other Layer | What drives the curl field: Internal uses the effect's own fractal noise (Speed and Direction active); This Layer uses the luminance of the layer the effect is applied to (brighter areas become peaks of the noise field; Mirror at Edge and Softness active); Other Layer uses the optional other_layer input (Source Mapping and Softness active). |
| input_speed | float | 20 | 0..100 | Internal mode drift speed of the internal noise field over time: 0 is completely static, higher values drift faster (drift = time * input_speed * 0.02 noise cells). Disabled for layer-based inputs. |
| direction | float | 0 | -360..360 (degrees) | Internal mode angle the field drifts in (0 = right, 90 = down in layer coordinates). Disabled for layer-based inputs. |
| source_mapping | enum | "Fill" | Fill, Center | Other Layer mapping: Fill samples other_layer with clamped edges everywhere; Center samples it 1:1 inside the layer bounds and treats uncovered coordinates as neutral mid-gray 0.5 (no gradient, no curl). NinoCut assumes the input shares the layer dimensions; pre-size it to the layer. |
| mirror_at_edge | bool | false | bool | This Layer only. Off: out-of-bounds samples clamp and the field fades smoothly toward neutral 0.5 over a border band of clamp(0.06*min(W,H), 2, 64) px. On: mirrored repeat sampling extends the layer seamlessly without edge falloff. |
| input_softness | float | 0 | 0..100 (percent) | Layer-based inputs only. Blurs the sampled input field with a 5-tap cross filter; blur radius = softness/100 * 0.05 * min(W, H) pixels (up to 5% of the smaller layer dimension). 0 uses the source as-is. |
| rotation | float | 0 | -1080..1080 (degrees) | Rotates the sampling domain counterclockwise on screen around the layer center. |
| uniform_scaling | bool | true | bool | On: Scale is used for both axes. Off: Scale Width and Scale Height are used. |
| scale | float | 100 | 1..10000 (percent) | Uniform scale of the noise field in percent. 100 maps the layer 1:1 (a 100 px internal noise cell); larger values zoom the noise in, smaller values zoom it out. |
| scale_width | float | 100 | 1..10000 (percent) | Horizontal scale in percent when Uniform Scaling is off. |
| scale_height | float | 100 | 1..10000 (percent) | Vertical scale in percent when Uniform Scaling is off. |
| offset | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Positions the noise field in normalized layer coordinates (0..1 = layer width/height). |
| evolution | float | 0 | -3600..3600 (degrees) | Global rotation angle in degrees applied to the curl noise field (added to Transform Rotation). Animate 0 -> 360 (or multiples) with Turbulence Speed and Speed (Input Noise) at 0 for a seamless loop. |
| turbulence_speed | float | 10 | 0..500 | How quickly the internal noise field boils over time (z-rate = time * turbulence_speed * 0.12 noise cells; default 10). 0 freezes turbulence. Independent of Input Noise. |
| noise_speed | float | 0 | 0..100 | Additional evolution rate for the fine detail octaves of the internal noise field (z_fine = z + time * noise_speed * 0.25). Distinct from the Input Noise drifting through space. |
| swirl | float | 0 | -360..360 (degrees) | Radial twist of the internal noise domain: coordinates are rotated by Swirl * r/(r+2) where r is the radius in 100 px noise cells. Higher values give tighter coiling, negative values reverse the swirl direction. |
| density | float | 0 | -100..100 | Radial density warp of internal noise coordinates: scale factor 1 + (density/100)*1.5/(1+r). Positive values pack finer detail toward the center; negative values spread features outward; 0 is uniform. |
| smoothness | float | 25 | 0..100 (percent) | Sharpness of the internal curl structure: mixes single-octave smooth noise (100%) with 3-octave detailed fbm noise (0%). Higher values soften and smooth the curl field. |
| vertical_bias | float | 50 | 0..100 (percent) | Dominant flow direction: curl vector is scaled by (2*(1-bias), 2*bias), so 0% flows horizontally only, 100% vertically only, and 50% blends both equally. |
| sample_count | int | 8 | 3..24 | Number of streamline integration steps traced in each direction (forward and backward) for the Final Render. Documented range 3..24; NinoCut caps the loop at 8 steps per direction for the 200M fuel budget, so values above 8 behave as 8. |
| sample_radius | float | 60 | 0..200 | Streamline integration length: each step advances Sample Radius * 0.25 pixels along the normalized curl direction. 0 produces soft underlying noise without flow lines; 200 produces long, fully defined streaks. |
| flow_softness | float | 50 | 0..100 (percent) | Separation of bright flow lines from the darker surroundings: mixes the blended soft-noise/line value (0%) with the pure streamline average (100%, crisply defined lines against the background). |
| edge_definition | float | 40 | 0..100 (percent) | Sharpness of flow line edges: raises the value to power mix(1, 2.5, edge) and gains up to 1.8x, pushing soft feathered strands toward sharper, brighter distinct lines. |
| flow_falloff | float | 35 | 0..100 (percent) | Spatial uniformity of flow lines: modulates the Final Render by mix(1, 0.25 + 1.5*mod, falloff) where mod blends the center field value and curl magnitude; 0 gives uniform lines, higher values brighten some areas and fade others. |
| view | enum | "Final Render" | Input Noise, Curl Generation, Final Render | Pipeline stage to display: Input Noise shows the scalar field before curling (grayscale); Curl Generation shows the raw curl vector field (R = 0.5 + 0.5*sign(vx)*magVis, G = 0.5 + 0.5*sign(vy)*magVis, B = magVis where magVis = clamp(/v/, 0, 1)); Final Render shows the flow-coherence pass with streamline integration. |
| contrast | float | 100 | 0..300 (percent) | Contrast around 0.5 applied to the Input Noise and Final Render views: (v - 0.5) * Contrast/100 + 0.5 + Brightness/100. Curl Generation keeps its raw diagnostic colors. |
| brightness | float | 0 | -100..100 (percent) | Luminance offset of the Input Noise and Final Render views (Brightness/100), applied with Contrast. |
| clip_hdr_results | bool | true | bool | When on, clamps the generated values to 0..1 so bright results stay displayable. When off, values remain unclamped in the pass pipeline; the RGBA8 output still quantizes to 0..1. |
| channel | enum | "RGB" | RGB, Red, Green, Blue, Alpha | Which output channel(s) receive the result: RGB writes the full color (grayscale for Input Noise / Final Render, direction color for Curl Generation) with opaque alpha; Red, Green and Blue write only that channel with the others 0 and alpha 1; Alpha writes the scalar intensity to alpha with RGB 0. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| other_layer | image | no | Optional Other Layer noise input (`--effect-input other_layer=<image>`) used when `input_noise` is `Other Layer`. Sampled 1:1 in native pixel space and assumed layer-sized; omitted samples as black. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| internal_smoke | Internal smoke-like flow lines at 80% scale with balanced vertical bias. | input_noise="Internal", scale=80, smoothness=35, vertical_bias=45, swirl=0, density=10, sample_count=8, sample_radius=55, flow_softness=55, edge_definition=45, flow_falloff=30, view="Final Render", contrast=140, brightness=0, channel="RGB" |
| internal_swirl_loop | Looped swirl pattern (speeds 0, swirl 180) with 70 px sample radius. | input_noise="Internal", input_speed=0, turbulence_speed=0, evolution=0, swirl=180, density=25, sample_count=8, sample_radius=70, flow_softness=65, edge_definition=55, flow_falloff=40, contrast=135 |
| internal_ink | Smooth, vertically biased ink swirls with negative swirl and bright edges. | input_noise="Internal", smoothness=60, vertical_bias=75, swirl=-60, sample_count=8, sample_radius=45, flow_softness=35, edge_definition=70, flow_falloff=55, contrast=150, brightness=-5 |
| this_layer_flow | Curl field computed from This Layer luminance with 15% softness and edge falloff. | input_noise="This Layer", mirror_at_edge=false, input_softness=15, sample_count=8, sample_radius=45, flow_softness=60, edge_definition=60, flow_falloff=30, contrast=130, view="Final Render" |
| mirrored_layer_tiles | Mirror at Edge on for seamless tiled curl flow from the layer luminance. | input_noise="This Layer", mirror_at_edge=true, input_softness=0, scale=80, sample_count=8, sample_radius=60, flow_softness=70, edge_definition=75, flow_falloff=20, contrast=140 |
| other_layer_wisps | Curl flow driven by the optional other_layer input with Fill mapping and 20% softness. | input_noise="Other Layer", source_mapping="Fill", input_softness=20, sample_count=8, sample_radius=55, flow_softness=60, edge_definition=65, flow_falloff=35, contrast=130 |
| other_layer_centered | Other Layer input sampled 1:1 with Center mapping (neutral gray outside bounds), rotated 20 degrees. | input_noise="Other Layer", source_mapping="Center", input_softness=10, rotation=20, scale=70, sample_count=8, sample_radius=50, flow_softness=50, edge_definition=50, flow_falloff=45 |
| vertical_flow | Strongly vertical flow (Vertical Bias 85%) with long 80 px traces. | input_noise="Internal", vertical_bias=85, sample_count=8, sample_radius=80, flow_softness=75, edge_definition=70, flow_falloff=60, contrast=145 |
| view_input_noise | Input Noise view showing the scalar field before curling. | input_noise="Internal", view="Input Noise", contrast=130, smoothness=50 |
| view_curl_generation | Curl Generation view showing the raw vector field as RGB. | input_noise="Internal", view="Curl Generation", scale=90, smoothness=25 |
| alpha_flow_matte | Final Render written to the alpha channel as a crisp flow matte. | input_noise="Internal", sample_count=8, sample_radius=65, flow_softness=60, edge_definition=80, flow_falloff=30, contrast=150, view="Final Render", channel="Alpha" |

## Defaults, ranges and NinoCut choices

Adobe documents Input Noise (Internal, This Layer, Other Layer), Speed 0..100 and Direction (Internal), Source Mapping Fill/Center and Mirror at Edge (layer inputs), Softness 0..100%, Transform (Scale/Scale Width/Scale Height slider max 1000, typed up to 10000, plus Offset and Rotation), Evolution as a global rotation angle, Turbulence Speed 0..500 default 10, Noise Speed, Swirl -360..360, Density -100..100 default 0, Smoothness 0..100%, Vertical Bias 0..100%, Sample Count 3..24, Sample Radius 0..200, Flow Softness / Edge Definition / Flow Falloff 0..100%, View (Input Noise, Curl Generation, Final Render), Contrast, Brightness, Clip HDR Results and Channel (RGB, individual channels, or Alpha). Adobe does not publish numeric defaults for most controls, the noise/fbm octave count, or the exact flow-coherence formula. NinoCut defaults: Input Noise `Internal`, Speed 20, Direction 0, Source Mapping `Fill`, Mirror at Edge off, Softness 0, Rotation 0, Uniform Scaling on, Scale 100, Offset [0,0], Evolution 0, Turbulence Speed 10, Noise Speed 0, Swirl 0, Density 0, Smoothness 25, Vertical Bias 50, Sample Count 8, Sample Radius 60, Flow Softness 50, Edge Definition 40, Flow Falloff 35, View `Final Render`, Contrast 100, Brightness 0, Clip HDR Results on, Channel `RGB`. The internal field uses 100 px cells and 3 detail octaves; Evolution rotates the field (loop with speeds 0); the curl gain 40, streamline stepping h = radius*0.25 and the flow formulas above are NinoCut definitions. Sample Count values above 8 are clamped to 8 in the shader.

## Limits and fuel

- Two render passes plus the final shader (3 of at most 8 passes). `cn_field` is closed-form for Internal (1 single-octave grid evaluation + 3 detail octaves, each 8 hash3 corners) and uses a 5-iteration cross loop for layer inputs. `cn_curl` performs 5 pass lookups. The final shader runs at most 8 loop iterations with 4 bilinear pass lookups each (32 lookup samples), no nested loops.
- Deterministic per pixel, frame and parameter set; no randomness or host clock.

## Usage

```pwsh
# Internal noise
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.curl_noise `
  --effect-preset internal_smoke --session-id <ID> --json

# Other Layer input
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.curl_noise `
  --effect-input other_layer=noise_map.png `
  --effect-preset other_layer_wisps --session-id <ID> --json
```
