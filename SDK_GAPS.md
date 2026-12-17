# NinoCut MainFX — SDK Gap Report

- **SDK investigated:** NinoCut plugin SDK 1.3.0 (NinoCut v1.3.0 release, 2026-12-17).
- **Sources read:** NinoCut-1.3.0-plugin-sdk.zip (README.md, TUTORIAL.md,
  template/{README.md,effect.ncut,marketplace.json}), NinoCut-1.3.0-skills.zip
  (skills/plugin-usage/SKILL.md), and read-only NinoCut docs
  (docs/plugin-sdk.md, docs/adr/0017-plugin-marketplace-sdk.md).
- **Repository rule:** implement an After Effects effect only if all required
  controls and processing can be expressed with the current SDK. If a required
  SDK feature is missing, record it here with the blocked effect and skip it for
  now. No gap in this file was needed by the 5 implemented effects.

## 1. Top blockers (why most After Effects effects cannot be ported yet)

1. **GAP-SUITE — one plugin repository can declare only one effect.** The SDK
   requires marketplace.json (schema ninocut.plugin/v2, type "effect", exactly
   one effect) at the repository root; the marketplace reads
   raw.../HEAD/marketplace.json and one plugin.wasm release asset. NinoCut-MainFX
   is a multi-effect suite, so it uses effects/<dir>/ subprojects and omits the
   root marketplace.json until suite support exists.
2. **GAP-PARAM-TYPES — only float parameters exist.** Controls for booleans,
   popup/enum choices, colors, 2D/3D points, curves, gradients and file/LUT data
   cannot be declared (max 64 float params per effect).
3. **GAP-ANIMATION — no documented keyframed parameter input.** The host passes
   one opaque static parameter blob per render call (--effect-params JSON object
   or hex f32 list); there is no documented per-frame/keyframed effect-parameter
   channel. Many AE controls (Transition Completion, angles, centers, phases)
   are animatable in AE.
4. **GAP-LOOPS — no loops, functions or arrays.** The DSL is straight-line
   per-pixel statements: max 1024 statements, 128 locals, 64 params, nesting 64;
   only ternary expressions. Variable-radius kernels, histograms, iterative
   algorithms and particle loops are impossible.
5. **GAP-MATH — missing math built-ins.** Only abs, min, max, clamp, mix, floor,
   ceil, round, sqrt exist. There is no pow/exp/log/exp2/log2 and no
   sin/cos/tan/asin/acos/atan/atan2. Exposure, gamma/levels, HSL, lens/polar/
   wave geometry and many color transforms need these.
6. **GAP-TEMPORAL / GAP-MULTI-INPUT / GAP-SAMPLING.** Effects see exactly one
   RGBA8 frame (no frame/time/fps/duration or previous/next frames) and exactly
   one input layer (no second layer, map, matte or background). sample_* only
   reads the original input with nearest-integer offsets, clamped to edges — no
   bilinear/bicubic/wrap filtering.
7. **GAP-NOISE-RNG / GAP-MULTIPASS-GLOBAL.** There is no randomness, noise
   primitive, state or multi-pass buffer. Procedural noise, grain, particles,
   auto-levels, glow, blur pyramids and edge-flow analysis are blocked.
8. **GAP-COLOR / GAP-OUTPUT.** Input and output are premultiplied RGBA8 of the
   same dimensions; there is no HDR/float pipeline, color-space metadata, or
   output resizing/growth.

## 2. What the SDK provides today

- Self-contained builder (Build.exe / build) compiling one effect.ncut file to a
  standalone WASM module exporting memory, alloc, dealloc, process
  (ninocut.effect/v1 ABI), with no imports/WASI/network/filesystem/clock/RNG.
- Per-pixel straight-line shader: writable r, g, b, a (normalized premultiplied
  RGBA8), read-only x, y, width, height; float locals; assignments; ternary.
- Float parameters via param("name"), max 64, packed little-endian f32 in
  declaration order with declared defaults when the blob is short.
- sample_r/g/b/a(dx, dy) from the original input at rounded integer offsets,
  clamped to image bounds.
- Built-ins: abs, min, max, clamp, mix, floor, ceil, round, sqrt.
- Metadata: static float params with optional min/max/description; no groups,
  units, UI hints, presets or non-float types.
- Deterministic output; same dimensions as input; RGBA8 premultiplied; no color
  space conversion.

## 3. Gap register

Gap codes match inventory/effects.json entries (gaps arrays). Counts show how
many of the 298 audited native After Effects effects list that gap (an effect
can list several gaps).

### 3.1 Packaging and parameters

| Code | Missing feature | Evidence in SDK 1.3.0 docs | Minimal SDK change needed | Audited native effects listing it |
| --- | --- | --- | --- | ---: |
| GAP-SUITE | Multi-effect suite repository / suite manifest / multiple release payloads | TUTORIAL.md §1 and §8: one plugin provides exactly one effect; marketplace.json at repo root with exactly one effect; one fixed plugin.wasm asset | Suite manifest (e.g. suite list + per-effect subprojects) or per-effect release assets understood by marketplace/CLI | (suite-level blocker — 1156 not-yet-implemented entries) |
| GAP-ANIMATION | Keyframed/per-frame parameter values for effect controls | TUTORIAL.md §4: --effect-params is one parameter blob at render time; no animation field in manifest or ABI | Pass per-frame parameter blob or keyframed parameter channels to plugin process calls | 0 explicitly coded (cross-cutting; affects animatable controls) |
| PARAM-BOOL | Boolean parameter type | TUTORIAL.md §1/§4: every parameter type must be "float"; bools not supported | bool param type with default/description | 57 |
| PARAM-ENUM | Integer/enum/popup/dropdown parameter type | TUTORIAL.md §1: type must be "float"; names are float-only | enum/dropdown param type with option values and default | 163 |
| PARAM-COLOR | Color parameter type (RGBA/RGB) | TUTORIAL.md §1: params only float | color param type (with optional alpha) | 91 |
| PARAM-POINT | 2D point/vector parameter type | TUTORIAL.md §1: params only float | vec2 param type | 97 |
| PARAM-3D | 3D vector/transform parameter types | TUTORIAL.md §1: params only float | vec3 / transform param types | 7 |
| PARAM-COMPLEX | Curve, gradient, LUT, path, matrix, grid or structured data params | TUTORIAL.md §1: params only finite float scalars | Structured param blobs / curve-LUT data types with documented packing | 12 |

### 3.2 Processing model and inputs

| Code | Missing feature | Evidence in SDK 1.3.0 docs | Minimal SDK change needed | Audited native effects listing it |
| --- | --- | --- | --- | ---: |
| TEMPORAL | Frame index, time, fps, duration, previous/next frames or frame history | TUTORIAL.md §3: no clock; effect sees current input only; §8: deterministic per pixel, no temporal data | Frame/time context values and/or temporal neighbor frame sampling ABI | 49 |
| MULTI-INPUT | Second/third input layers, maps, mattes, backgrounds, layer selectors | TUTORIAL.md §3/§8: one RGBA8 input buffer only | Named additional input buffers + layer selector metadata | 46 |
| TRANSITION | Two-input transition semantics with source A/B and completion control | Same single-input limit; no transition plugin type or completion contract | Transition plugin contract or second input + frame-stable two-source ABI | 17 |
| SAMPLING | Bilinear/bicubic sampling, wrap/repeat addressing, variable-offset filters, radius/LOD/mip access | TUTORIAL.md §3 sample_*: rounded integer offsets from current pixel, original buffer, clamped to edges | Continuous-offset sampling with filter modes and address modes (clamp/wrap/mirror) | 44 |
| MULTI-CHANNEL-DATA | Auxiliary EXR depth/ID/Cryptomatte channels and float buffers | TUTORIAL.md §3: RGBA8 only; §8: RGBA8 premultiplied input/output | Multi-channel/float render buffers and AOV selection | 8 |
| HOST-PATHS | Mask paths, shape paths, brush strokes, grid/control-point meshes from host | TUTORIAL.md §3: only pixel buffers/params; no path input | Path/point-list input parameters or host geometry buffers | 7 |
| HOST-TRACKING | Tracked points, masks, planar/3D camera, roto data | No host-tracking inputs in ABI | Tracking/camera data interface or host-side effect modules | 4 |
| 3D | 3D camera, lights, meshes, depth buffer | Effect ABI is 2D image + scalars only | 3D scene/render pipeline access (outside shader ABI) | 6 |
| HOST-3D | 3D application bridge (CINEWARE) | Not supported by effect-only WASM ABI | Separate host feature, not an effect plugin | 1 |
| VR-PROJECTION | 360/VR equirectangular/spherical projection awareness | Single 2D RGBA8 image; no projection metadata | Projection metadata + sampling helpers for 360/VR | 12 |
| AUDIO-INPUT | Audio samples/buffers for audio effects and visualizers | Effect ABI is image-only | Audio buffer input or separate audio effect ABI | 16 |
| DSP-FILTER | Audio filter DSP (EQ, high/low pass) | No audio inputs/DSP ABI | Audio effect ABI with buffers and time | 3 |
| DSP-DYNAMICS | Audio compression/gate/de-esser dynamics | No audio inputs/DSP ABI | Audio effect ABI with envelope/dynamics helpers or loops | 3 |
| DSP-NONLINEAR | Audio distortion/waveshaping | No audio inputs | Audio effect ABI | 1 |
| DSP-MODULATION | Audio modulation (flange/chorus/modulator) | No audio inputs or delay history | Audio effect ABI with delay buffers | 1 |
| DSP-OSCILLATOR | Audio tone/oscillator generation | No audio output | Audio generator ABI | 1 |

### 3.3 Language, math, noise and precision

| Code | Missing feature | Evidence in SDK 1.3.0 docs | Minimal SDK change needed | Audited native effects listing it |
| --- | --- | --- | --- | ---: |
| LOOPS | Loops, functions, arrays, dynamic kernel sizes | TUTORIAL.md §3: no loops or branches; max 1024 statements, 128 locals, 64 nesting; only ternary | Bounded loops, user functions, local arrays and/or dynamic sampling loops | 80 |
| MATH-TRIG | sin, cos, tan, asin, acos, atan, atan2 | TUTORIAL.md §3 built-in function table lists only abs/min/max/clamp/mix/floor/ceil/round/sqrt | Add trig/inverse-trig built-ins | 57 |
| MATH-POW-EXP-LOG | pow, exp, exp2, log, log2 | Same built-in table; only sqrt | Add power/exponential/log built-ins | 19 |
| NOISE-RNG | Random, hash, value/Perlin/simplex/Worley/fractal noise, seeded RNG state | TUTORIAL.md §3/§8: no randomness, clock, external state | Seeded noise/RNG built-ins with explicit seed params | 30 |
| NOISE-RNG (PARTICLES, SIMULATION) | Particle systems, physics, stateful simulations | Per-pixel deterministic shader only; no state or time | Separate simulation/particle ABI (not expressible as a simple DSL extension) | 15 + 1 |
| COLOR-BITDEPTH | 16/32-bit float, HDR values >1, linear working space, color-space metadata | TUTORIAL.md §3/§8: RGBA8 normalized premultiplied; no color-space conversion; output clamped 0..1 | Float/HDR buffers, linear workflow and color-space tags | 11 |
| MULTIPASS-GLOBAL | Intermediate buffers, histograms, blur pyramids, global analysis | TUTORIAL.md §3: every pixel is an independent function of input neighbors; no shared state | Multi-pass effect graphs or global buffers/reductions | 23 |
| EDGE-ANALYSIS | Per-frame structure-tensor/contour-flow/edge-flow analysis | Single-pass per-pixel model | Multi-pass analysis buffers (structure tensors, flow fields) | 1 |
| ML | Machine-learning inference (upscale/detail synthesis) | No model/GPU access in WASM effect ABI | Separate ML pipeline or host effect | 1 |
| OUTPUT-DIMENSIONS | Resolution changes / upscaling effects | TUTORIAL.md §3: output dimensions always equal input dimensions | Variable output dimensions and scale ABI | 1 |
| OUTPUT-BOUNDS | Growing layer bounds / expanded render region | Same fixed dimensions | Bounds/region metadata and padded output contract | 1 |
| EXTERNAL-DATA | LUT/OCIO/ICC/AMP files, fonts, external profiles | No filesystem/network/host calls; params are floats only | Embedded data params or host-provided LUT/profile buffers | 8 |
| TEXT-ENGINE | Text/font layout and rasterization (Numbers/Timecode) | No text/font APIs in effect ABI | Host text-layout/font input or text generator contract | 2 |
| EXPRESSION-CONTROLS | After Effects expression-control widgets (Slider, Angle, Point, Color, Checkbox, Layer, Dropdown, 3D Point) | These are non-visual expression primitives in AE, not image effects; NinoCut has its own node/animation model | No direct equivalent needed; use NinoCut animation nodes/expressions instead | 8 |
| LEGACY | Obsolete AE effects not prioritized | Superseded effects (Fast Blur, basic text/3D, etc.) | Only relevant after modern equivalents gain required gaps | 8 |

## 4. Gap-count summary for the audited native After Effects effects

- Audited native effects: 303 (After Effects 27.0.1).
- Implemented: 5 (no gaps required).
- Skipped with recorded gaps: 298.
- Gap incidence (effects listing each code, highest first):
  PARAM-ENUM 163, PARAM-POINT 97, PARAM-COLOR 91, LOOPS 80, PARAM-BOOL 57,
  MATH-TRIG 57, TEMPORAL 49, MULTI-INPUT 46, SAMPLING 44, NOISE-RNG 30,
  MULTIPASS-GLOBAL 23, MATH-POW-EXP-LOG 19, TRANSITION 17, AUDIO-INPUT 16,
  PARTICLES 15, PARAM-COMPLEX 12, VR-PROJECTION 12, COLOR-BITDEPTH 11,
  MULTI-CHANNEL-DATA 8, EXPRESSION-CONTROLS 8, EXTERNAL-DATA 8, LEGACY 8,
  PARAM-3D 7, HOST-PATHS 7, 3D 6, HOST-TRACKING 4, DSP-FILTER 3,
  DSP-DYNAMICS 3, TEXT-ENGINE 2; plus 1 each for HOST-3D, EDGE-ANALYSIS,
  OUTPUT-DIMENSIONS, ML, DSP-NONLINEAR, OUTPUT-BOUNDS, DSP-MODULATION,
  DSP-OSCILLATOR, SIMULATION.

## 5. Effects most worth revisiting first when SDK gaps close

| If SDK adds... | These skipped effects become implementable quickly |
| --- | --- |
| bool + enum params | Invert, Find Edges, Channel Mixer, CC Threshold, CC Threshold RGB, CC Color Offset, Offset (with enum + point), Motion Tile, Fast Box Blur, Gaussian Blur, Directional Blur, Radial Blur, Noise |
| color + point params | Tint, Tritone, Photo Filter, Fill, Gradient Ramp, 4-Color Gradient, Checkerboard, Circle, Ellipse, Grid, Drop Shadow, CC Vignette, CC Tiler |
| trig + pow/exp/log | Exposure, Gamma/Pedestal/Gain, Levels, Levels (Individual Controls), Hue/Saturation, Color Balance (HLS), Mirror, Transform, Twirl, Spherize, Ripple, Wave Warp, Optics Compensation |
| loops + bilinear sampling | Unsharp Mask, Gaussian/Fast Box/Directional/Channel/Radial blur, Mosaic, Median, Dust & Scratches, Bezier Warp, Mesh Warp, Corner Pin, Smoke-free sharpen/unsharp variants |
| temporal + multi-input | All 17 Transition effects, Echo, Pixel Motion Blur, Posterize Time, Time Difference, Time Displacement, Timewarp, CC Force Motion Blur, CC Wide Time, Compound Blur, Displacement Map, 3D Glasses, Gradient Wipe |
| noise/RNG + multipass | Noise, Noise Alpha, Noise HLS, Fractal Noise, Turbulent Noise, Curl Noise, Add Grain, Match Grain, Remove Grain, Glow, Contour Paint, Roughen Edges, Scatter, Brush Strokes, Equalize, Auto Levels, Auto Color |
| 360/VR projection + trig/sampling | All 12 VR effects |
| float/HDR + external data | Exposure/HDR effects, Apply Color LUT, Cineon Converter, Color Profile Converter, OCIO transforms, PS Arbitrary Map, CC Overbrights, HDR Compander, HDR Highlight Compression |
| audio ABI | All 14 native Audio effects, Audio Spectrum, Audio Waveform |
| 3D/particles ABI | All Perspective 3D/Cylinder/Sphere effects, Simulation effects, Card Dance, Shatter, Wave World, Particle Playground, CC Particle World and related CC particle effects |

## 6. Not gaps (already work well in SDK 1.3.0)

- Scalar-only pointwise color/tone effects (the 5 implemented effects).
- Fixed small-neighborhood RGB filters using sample_* (Sharpen; Find Edges would
  work once the Invert boolean can be represented).
- Deterministic sandboxed WASM effects with float parameters, multi-frame
  rendering via NinoCut, local install/enable and per-render --effect-params.
- Long parameter lists up to 64 floats (plenty for simple effects, not for
  multi-section AE effects).
- Clear typed builder diagnostics with JSON output and atomic builds.

## 7. Cross-cutting limitations that are not blocking the current 5 effects

- **Performance/GPU:** no GPU access in the shader ABI; large kernels would be
  slow even if loops existed.
- **Parameter UX metadata:** no parameter grouping, labels/units, angle dials,
  color swatches or presets; only flat float names, min/max and descriptions.
- **No root marketplace entry for suites:** until GAP-SUITE is resolved, the
  NinoCut marketplace entry pointing at NinoCut-MainFX cannot resolve a
  single root marketplace.json; each effect can still be installed locally from
  its subdirectory.
