# NinoCut MainFX — SDK 1.5.1 / Plugin v3 Gap and Skip Report

Date: 2026-12-18. Supersedes the v1.3 report in SDK_GAPS.md (kept as historical record).
Toolchain: NinoCut CLI 1.5.1, NinoCut plugin SDK 1.5.1 (Build.exe 1.5.1), manifest ninocut.plugin/v3, suite manifest ninocut.plugin-suite/v1.

## 1. Outcome

The repository was reset to the official suite layout: root marketplace.json (ninocut.plugin-suite/v1) plus one independently buildable project per effect under plugins/<slug>/ (marketplace.json v3, effect.ncut, plugin.wasm, README.md, SKILL.md). The five existing effects were migrated from effects/ to plugins/ and upgraded to v3 manifests with their plugin IDs preserved.

Catalog totals (inventory/effects.json):

| Status | Count | Meaning |
| --- | --- | --- |
| implemented | 55 | Native AE effects ported, built with SDK 1.5.1, installed and smoke-tested with NinoCut CLI 1.5.1. |
| skipped | 94 | Native AE effects genuinely blocked by a missing SDK/host capability (or external proprietary engine/data). Recorded below with gap codes. |
| deferred | 154 | Native AE effects expressible with SDK v3 (not blocked by a missing SDK feature) but not ported in this pass. Recorded below as the v3 backlog. |
| pending | 858 | Third-party catalog effects (Sapphire, Continuum, Universe, etc.) not yet audited. |
| total catalog | 1161 | 1,161 entries from AFTER_EFFECTS_EFFECT_CATALOG.md. |

Native After Effects 27.0.1 triage: **303 = 55 implemented + 94 skipped + 154 deferred**. Of the implementation set, 5 effects existed before (upgraded to v3) and 50 are new ports.

## 2. What SDK v3 unblocked

- Rich typed params: float, int, bool, enum, color, vec2/vec3/vec4 (plus curve/gradient/lut/matrix/path, not needed by the current batch), keyframes and presets.
- Up to 16 extra inputs (image/matte/map/background/previous_frame/next_frame/data) and a required second image input (role image) for two-input transitions.
- Up to 8 passes, buffers, functions, loops/if, full math (trig, pow, exp, log, hypot, smoothstep, mod), deterministic hash/noise/RNG.
- Bilinear/bicubic sampling with clamp/repeat/mirror addressing, previous/next frame sampling, and plugin SKILL.md files delivered via --get-skills.

## 3. Implemented effects (55)

### Blur & Sharpen (8)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | 3 | 3 | — |
| plugins/channel_blur | Channel Blur | fx-native-channel-blur | 6 | 3 | — |
| plugins/directional_blur | Directional Blur | fx-native-directional-blur | 2 | 2 | — |
| plugins/fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | 4 | 3 | — |
| plugins/gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | 3 | 2 | — |
| plugins/radial_blur | Radial Blur | fx-native-radial-blur | 4 | 5 | — |
| plugins/sharpen | Sharpen | fx-native-sharpen | 1 | 2 | — |
| plugins/unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | 3 | 3 | — |

### Channel (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/invert | Invert | fx-native-invert | 2 | 2 | — |
| plugins/remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | 2 | 4 | — |
| plugins/set_channels | Set Channels | fx-native-set-channels | 8 | 4 | red_source:image, green_source:image, blue_source:image, alpha_source:image |
| plugins/shift_channels | Shift Channels | fx-native-shift-channels | 4 | 3 | — |

### Color Correction (12)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | 2 | 2 | — |
| plugins/cc_toner | CC Toner | fx-native-cc-toner | 7 | 2 | — |
| plugins/channel_mixer | Channel Mixer | fx-native-channel-mixer | 13 | 2 | — |
| plugins/color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | 3 | 0 | — |
| plugins/exposure | Exposure | fx-native-exposure | 13 | 0 | — |
| plugins/gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | 13 | 0 | — |
| plugins/hue_saturation | Hue/Saturation | fx-native-hue-saturation | 25 | 3 | — |
| plugins/levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | 27 | 0 | — |
| plugins/photo_filter | Photo Filter | fx-native-photo-filter | 4 | 2 | — |
| plugins/tint | Tint | fx-native-tint | 4 | 2 | — |
| plugins/tritone | Tritone | fx-native-tritone | 4 | 1 | — |
| plugins/vibrance | Vibrance | fx-native-vibrance | 2 | 2 | — |

### Distort (7)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/corner_pin | Corner Pin | fx-native-corner-pin | 4 | 4 | — |
| plugins/mirror | Mirror | fx-native-mirror | 2 | 2 | — |
| plugins/offset | Offset | fx-native-offset | 2 | 2 | — |
| plugins/optics_compensation | Optics Compensation | fx-native-optics-compensation | 6 | 5 | — |
| plugins/polar_coordinates | Polar Coordinates | fx-native-polar-coordinates | 2 | 3 | — |
| plugins/twirl | Twirl | fx-native-twirl | 3 | 2 | — |
| plugins/wave_warp | Wave Warp | fx-native-wave-warp | 8 | 5 | — |

### Generate (4)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/checkerboard | Checkerboard | fx-native-checkerboard | 9 | 6 | — |
| plugins/circle | Circle | fx-native-circle | 8 | 6 | — |
| plugins/gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | 7 | 2 | — |
| plugins/grid | Grid | fx-native-grid | 11 | 6 | — |

### Keying (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/extract | Extract | fx-native-extract | 5 | 3 | — |

### Noise & Grain (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/noise | Noise | fx-native-noise | 3 | 2 | — |

### Obsolete (3)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/color_key | Color Key | fx-native-color-key | 4 | 3 | — |
| plugins/fast_blur | Fast Blur | fx-native-fast-blur | 3 | 4 | — |
| plugins/luma_key | Luma Key | fx-native-luma-key | 5 | 3 | — |

### Perspective (1)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/drop_shadow | Drop Shadow | fx-native-drop-shadow | 6 | 3 | — |

### Stylize (9)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/cc_threshold | CC Threshold | fx-native-cc-threshold | 4 | 0 | — |
| plugins/cc_threshold_rgb | CC Threshold RGB | fx-native-cc-threshold-rgb | 7 | 0 | — |
| plugins/color_emboss | Color Emboss | fx-native-color-emboss | 4 | 2 | — |
| plugins/emboss | Emboss | fx-native-emboss | 4 | 2 | — |
| plugins/find_edges | Find Edges | fx-native-find-edges | 2 | 2 | — |
| plugins/glow | Glow | fx-native-glow | 14 | 3 | — |
| plugins/mosaic | Mosaic | fx-native-mosaic | 3 | 2 | — |
| plugins/posterize | Posterize | fx-native-posterize | 1 | 2 | — |
| plugins/threshold | Threshold | fx-native-threshold | 1 | 3 | — |

### Transition (5)

| Directory | After Effects effect | Catalog ID | Params | Presets | Extra inputs |
| --- | --- | --- | --- | --- | --- |
| plugins/block_dissolve | Block Dissolve | fx-native-block-dissolve | 3 | 3 | to:image |
| plugins/iris_wipe | Iris Wipe | fx-native-iris-wipe | 5 | 3 | to:image |
| plugins/linear_wipe | Linear Wipe | fx-native-linear-wipe | 3 | 3 | to:image |
| plugins/radial_wipe | Radial Wipe | fx-native-radial-wipe | 5 | 2 | to:image |
| plugins/venetian_blinds | Venetian Blinds | fx-native-venetian-blinds | 3 | 3 | to:image |

## 4. Still skipped — true SDK / host gaps (94)

Gap codes may co-occur on one effect, so the per-code counts below sum to more than the number of skipped effects. Definitions:

| Gap code | Effects | What is missing |
| --- | --- | --- |
| AUDIO-ABI | 16 | Audio sample/DSP processing; v3 has no audio buffers or audio ABI. |
| HOST-MASK-PATH | 12 | Needs host layer masks / animated mask paths (or mask-mode combinations) selected inside the effect; v3 path params are static, <=64 points and not host masks. |
| 3D-CHANNEL-EXR | 8 | Reads auxiliary 3D/EXR channels (Z-depth, Object/Material ID, normals, Cryptomatte and ProEXR metadata) unavailable to v3, whose inputs are RGBA8 only. |
| HOST-EXPRESSION | 8 | Non-image Expression Controls controller consumed by host expressions on other properties; v3 effects only transform pixels and cannot expose linked controls. |
| MULTI-FRAME-HISTORY | 7 | Needs arbitrary neighbouring/reference frames beyond the declared nearest +/-1 previous_frame/next_frame inputs (temporal smoothing, pivot frames, multi-frame windows). |
| SIMULATION-STATEFUL | 7 | Needs persistent per-particle/grid simulation state across frames (birth/lifetime physics, collisions, PDE wave solver, pre-roll) that stateless v3 cannot hold. |
| GLOBAL-STATS | 6 | Needs frame-wide or cross-pixel reduction/statistics (histogram, percentile, mean, clustering) that independent per-pixel passes cannot compute. |
| FONT-TEXT | 5 | Requires font glyph rasterization/text layout (AE fonts/styles); v3 has no fonts or text rasterizer. |
| OCIO-ENGINE | 5 | Needs OpenColorIO config-driven transforms/looks and/or external .ccc/.cube files. |
| TEMPORAL-FRAME-FETCH | 5 | Needs arbitrary past/future frame sampling or another layer time-offset frame beyond nearest +/-1 prev/next inputs. |
| HOST-TRACKING | 4 | Host-level motion/planar tracking, camera solve, stabilization or external roto/tracking data. |
| OPTICAL-FLOW | 4 | Needs dense optical-flow/motion-vector estimation across frames. |
| PARAM-HISTORY | 4 | Needs past animated parameter/brush keyframe history over a trailing time window (pulse waveform, painted brush path), unavailable in the per-frame ABI. |
| HDR-INPUT | 3 | Needs >1.0 float/HDR source values; v3 implicit source and image inputs are RGBA8 premultiplied (rgba32f applies only to passes/output). |
| OUTPUT-DIMENSIONS | 3 | Needs output/layer-bounds growth or changed output dimensions/layout; host ABI renders same-size layers and does not grow bounds. |
| EXTERNAL-DATA | 2 | Needs user-selected external files/formats (3D LUT .cube/.3dl, Photoshop .acv arbitrary map) not representable by v3 params/inputs. |
| HOST-MOTION-BLUR | 2 | Needs host subframe/intermediate motion-blur sampling or synthesized motion-vector subframes. |
| CONTOUR-TRACE | 1 | Needs ordered connected contour/edge-chain tracing along pixel topology. |
| EXTERNAL-RENDER-ENGINE | 1 | Depends on an external proprietary render engine/scene format (Cinema 4D / CineRender, Live Link). |
| FLOOD-FILL | 1 | Needs seed-based connected-region flood fill / region growing across pixels. |
| HOST-3D-CAMERA | 1 | Needs active host composition 3D camera transform/lighting linkage (e.g. CC Environment viewed through an AE comp camera). |
| HOST-BRUSH-MESH | 1 | Needs interactive brush-painted distortion mesh/freeze data stored in host effect UI state. |
| HOST-STACK-INPUT | 1 | Needs access to the layer original source before preceding stacked effects (effect-stack linkage). |
| HOST-TIME-REMAPPING | 1 | Host-level frame-rate/time sampling control of the layer and upstream stack. |
| ICC-PROFILE | 1 | Needs ICC profile parsing/color-management transform engine (embedded profiles, rendering intents, black-point compensation). |
| LEGACY-HOST-DATA | 1 | Requires legacy host/plugin data whose generating pipeline no longer exists (legacy Mocha shape paste data). |
| MESH-GRID-DATA | 1 | Needs host interactive mesh-editor data (up to 31x31 Bezier patch grid with animatable vertices/tangents) exceeding v3 param limits. |

Skipped effects (full list):

### 3D Channel (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Channel Extract | fx-native-3d-channel-extract | 3D-CHANNEL-EXR | Reads Z-depth/ID/normal/UV/coverage auxiliary channels from RLA/RPF/EXR footage; v3 only sees RGBA8 layers. |
| Cryptomatte | fx-native-cryptomatte | 3D-CHANNEL-EXR | Needs Cryptomatte ID-pass layers and EXR metadata strings plus comp-view object click-picking; no EXR metadata/channel access. |
| Depth Matte | fx-native-depth-matte | 3D-CHANNEL-EXR | Slices geometry using depth from the auxiliary Z channel of 3D image sequences; RGBA inputs carry no depth channel. |
| Depth of Field | fx-native-depth-of-field | 3D-CHANNEL-EXR | Defocus driven by the auxiliary depth channel of imported 3D renders; depth channel unavailable to v3. |
| EXtractoR | fx-native-extractor | 3D-CHANNEL-EXR | fnord ProEXR plugin copying arbitrary floating-point EXR layers/channels into RGBA directly from footage; needs EXR channel access. |
| Fog 3D | fx-native-fog-3d | 3D-CHANNEL-EXR | Depth-based fog using the auxiliary depth channel (optional gradient layer); no auxiliary channel access. |
| ID Matte | fx-native-id-matte | 3D-CHANNEL-EXR | Isolates via Object/Material ID and coverage auxiliary channels of RLA/RPF/EXR; unavailable. |
| IDentifier | fx-native-identifier | 3D-CHANNEL-EXR | fnord ProEXR plugin extracting non-image OpenEXR ID channels (Object/Material IDs) as colors/luma/alpha/raw; unavailable. |

### Audio (14)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Backwards | fx-native-backwards | AUDIO-ABI | Reverses layer audio waveform with channel swap; audio-only, v3 has no audio buffers. |
| Bass & Treble | fx-native-bass-treble | AUDIO-ABI | Audio tone shaping (low/high frequency boost/cut); audio-only DSP, no audio ABI. |
| Compressor | fx-native-compressor | AUDIO-ABI | Dynamics compression with attack/release/makeup gain; audio-only DSP, no audio ABI. |
| De-esser | fx-native-de-esser | AUDIO-ABI | Sibilance-band attenuation on audio; audio-only DSP, no audio ABI. |
| Delay | fx-native-delay | AUDIO-ABI | Audio delay/echo effect; audio-only DSP, no audio ABI. |
| Distortion | fx-native-distortion | AUDIO-ABI | Audio waveshaping distortion; audio-only DSP, no audio ABI. |
| Flange & Chorus | fx-native-flange-chorus | AUDIO-ABI | Audio modulation/flanging/chorus; audio-only DSP, no audio ABI. |
| Gate | fx-native-gate | AUDIO-ABI | Audio noise gate; audio-only DSP, no audio ABI. |
| High-Low Pass | fx-native-high-low-pass | AUDIO-ABI | Audio high-pass/low-pass filtering; audio-only DSP, no audio ABI. |
| Modulator | fx-native-modulator | AUDIO-ABI | Audio modulation effect; audio-only DSP, no audio ABI. |
| Parametric EQ | fx-native-parametric-eq | AUDIO-ABI | Multi-band parametric equalizer; audio-only DSP, no audio ABI. |
| Reverb | fx-native-reverb | AUDIO-ABI | Audio reverberation; audio-only DSP, no audio ABI. |
| Stereo Mixer | fx-native-stereo-mixer | AUDIO-ABI | Stereo channel level/pan mixing; audio-only DSP, no audio ABI. |
| Tone | fx-native-tone | AUDIO-ABI | Audio tone generator/filter; audio-only DSP, no audio ABI. |

### Blur & Sharpen (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Camera-Shake Deblur | fx-native-camera-shake-deblur | MULTI-FRAME-HISTORY, OPTICAL-FLOW | Finds sharp frames around each blurry frame over Blur Duration and reconstructs via optical-flow warping. |

### Boris FX Mocha (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Mocha AE | fx-native-mocha-ae | HOST-TRACKING | Planar tracker/spline roto GUI exporting Corner Pin/Transform/Mask track data; host-level tracking tool. |

### Channel (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Composite | fx-native-cc-composite | HOST-STACK-INPUT | Composites preceding stacked effects' result with the layer's original pre-effect source using AE transfer modes; v3 effect only receives current input, not original layer. |

### CINEMA 4D (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CINEWARE | fx-native-cineware | EXTERNAL-RENDER-ENGINE | Renders .c4d/CineRender scenes via Maxon Cinema 4D engine with Live Link, cameras, takes and multi-pass; proprietary external renderer. |

### Color Correction (13)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Auto Color | fx-native-auto-color | GLOBAL-STATS, MULTI-FRAME-HISTORY | Auto black/white clipping, midtone snapping and temporal smoothing/scene detect need frame-wide histogram and adjacent-frame analysis. |
| Auto Contrast | fx-native-auto-contrast | GLOBAL-STATS, MULTI-FRAME-HISTORY | Frame-wide min/max mapping plus temporal smoothing/scene detect across adjacent frames. |
| Auto Levels | fx-native-auto-levels | GLOBAL-STATS, MULTI-FRAME-HISTORY | Per-channel frame-wide histogram mapping with temporal smoothing/scene detect across adjacent frames. |
| Color Link | fx-native-color-link | GLOBAL-STATS | Colorizes layer with average pixel value of a source layer; needs cross-pixel mean reduction over another layer. |
| Color Stabilizer | fx-native-color-stabilizer | MULTI-FRAME-HISTORY | Samples 1-3 points on a pivot frame and stabilizes later frames against it; needs pivot/reference frame and temporal window. |
| Equalize | fx-native-equalize | GLOBAL-STATS | Histogram equalization/redistribution across the whole frame (excluding alpha 0); needs global histogram. |
| OCIO CDL Transform | fx-native-ocio-cdl-transform | OCIO-ENGINE | Applies a CDL node from an external .ccc collection selected by ccc-id via OpenColorIO. |
| OCIO Color Space Transform | fx-native-ocio-color-space-transform | OCIO-ENGINE | Applies arbitrary config-driven OpenColorIO color-space transforms. |
| OCIO Display Transform | fx-native-ocio-display-transform | OCIO-ENGINE | Applies OCIO display device/view transforms populated from the project OCIO config. |
| OCIO File Transform | fx-native-ocio-file-transform | OCIO-ENGINE | Applies an external LUT/CDL via OpenColorIO engine; external file and OCIO config dependency. |
| OCIO Look Transform | fx-native-ocio-look-transform | OCIO-ENGINE | Applies a config-defined OpenColorIO Look between color spaces. |
| PS Arbitrary Map | fx-native-ps-arbitrary-map | EXTERNAL-DATA | Loads a Photoshop .acv arbitrary map file and cycles phase; external legacy map file/datatype unavailable. |
| Shadow/Highlight | fx-native-shadow-highlight | GLOBAL-STATS, MULTI-FRAME-HISTORY | Auto Amounts, Temporal Smoothing and Scene Detect need frame-wide analysis and adjacent-frame history; manual spatial mode alone would be expressible. |

### Distort (7)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Ripple Pulse | fx-native-cc-ripple-pulse | PARAM-HISTORY | Ripples span past Time Span of animated Pulse Level keyframes; per-frame ABI lacks historical parameter waveform. |
| Liquify | fx-native-liquify | HOST-BRUSH-MESH, HOST-MASK-PATH | Interactive brush-painted distortion mesh with reconstruction tools and freeze-area mask; host brush/mesh UI data not expressible as params. |
| Mesh Warp | fx-native-mesh-warp | MESH-GRID-DATA | Up to 31x31 Bezier patch mesh edited interactively with per-vertex tangents; exceeds v3 param limits. |
| Reshape | fx-native-reshape | HOST-MASK-PATH | Morphs between source/destination/boundary masks on the layer with correspondence pairs; needs host mask selection. |
| Rolling Shutter Repair | fx-native-rolling-shutter-repair | MULTI-FRAME-HISTORY, OPTICAL-FLOW | Unwarps rolling-shutter frames using optical-flow/pixel-motion retiming or sparse tracking across frames. |
| Smear | fx-native-smear | HOST-MASK-PATH | Drags a closed source mask to an offset with boundary mask protection; requires host layer masks. |
| Warp Stabilizer | fx-native-warp-stabilizer | HOST-TRACKING | Analyzes and stabilizes camera motion/rolling shutter and auto-scales/crops across the clip; host tracking solver. |

### Expression Controls (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Point Control | fx-native-3d-point-control | HOST-EXPRESSION | Supplies a 3D point value referenced by host expressions; not a pixel effect and cannot expose expression-linked controls. |
| Angle Control | fx-native-angle-control | HOST-EXPRESSION | Supplies an angle value to host expressions; no host expression linkage in v3. |
| Checkbox Control | fx-native-checkbox-control | HOST-EXPRESSION | Supplies a boolean switch to host expressions; no host expression linkage in v3. |
| Color Control | fx-native-color-control | HOST-EXPRESSION | Supplies a color value to host expressions; no host expression linkage in v3. |
| Dropdown Menu Control | fx-native-dropdown-menu-control | HOST-EXPRESSION | Supplies a menu index to host expressions; no host expression linkage in v3. |
| Layer Control | fx-native-layer-control | HOST-EXPRESSION | Supplies another layer reference to host expressions; no host layer/expression linkage in v3. |
| Point Control | fx-native-point-control | HOST-EXPRESSION | Supplies a 2D point value to host expressions; no host expression linkage in v3. |
| Slider Control | fx-native-slider-control | HOST-EXPRESSION | Supplies a numeric slider value to host expressions; no host expression linkage in v3. |

### Generate (10)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Audio Spectrum | fx-native-audio-spectrum | AUDIO-ABI, HOST-MASK-PATH | Displays audio frequency-band spectrum from layer audio, optionally along a mask path; needs audio buffers. |
| Audio Waveform | fx-native-audio-waveform | AUDIO-ABI, HOST-MASK-PATH | Displays audio waveform from layer audio, optionally along a mask path; needs audio buffers. |
| CC Glue Gun | fx-native-cc-glue-gun | PARAM-HISTORY | Deposits blobby paint along animated Brush Position keyframe path with Time Span lifespan; needs historical keyframed brush path. |
| Fill | fx-native-fill | HOST-MASK-PATH | Fills the layer's host masks with a color; v3 cannot read layer masks and static path params cannot replicate animated mask sets. |
| Paint Bucket | fx-native-paint-bucket | FLOOD-FILL | Seed-based flood fill grows across connected matching pixels; sequential region connectivity cannot be computed by independent per-pixel passes. |
| Radio Waves | fx-native-radio-waves | SIMULATION-STATEFUL, PARAM-HISTORY, HOST-MASK-PATH | Emits wave strokes born over time with birth-snapshotted parameters/lifespan and optional mask-based wave shapes. |
| Scribble | fx-native-scribble | HOST-MASK-PATH | Fills/strokes closed layer masks with zigzag hand-drawn scribble paths; needs host masks. |
| Stroke | fx-native-stroke | HOST-MASK-PATH | Strokes layer mask paths with brush hardness/spacing/paint style; needs host masks (static 64-point path params insufficient for mask stacks). |
| Vegas | fx-native-vegas | CONTOUR-TRACE, HOST-MASK-PATH | Places running-light strokes along ordered image contours or mask/path; needs connected contour tracing and host masks. |
| Write-on | fx-native-write-on | PARAM-HISTORY | Deposits brush marks along animated Brush Position with stroke/brush lifetime history tied to past keyframes. |

### Immersive Video (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| VR Converter | fx-native-vr-converter | OUTPUT-DIMENSIONS | Converts between 2D/equirectangular/cubic/spherical formats with different output layouts/canvas shapes; host cannot change output dimensions/layout. |
| VR Sphere to Plane | fx-native-vr-sphere-to-plane | OUTPUT-DIMENSIONS | Renders flat 2D view from 360 sphere with user-set Output Frame Width and Output Frame Ratio; requires custom output dimensions that host does not support. |

### Keying (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Inner/Outer Key | fx-native-inner-outer-key | HOST-MASK-PATH | Uses foreground/background/additional/cleanup layer masks to extract matte and decontaminate edges; needs host masks. |

### Matte (1)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Mocha shape | fx-native-mocha-shape | HOST-TRACKING, LEGACY-HOST-DATA | Obsolete plugin rendering Mocha roto/shape data into mattes; depends on external Mocha tracking/roto data. |

### Obsolete (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Basic Text | fx-native-basic-text | FONT-TEXT | Places styled AE text onto a layer; no font rasterizer or text layout in v3. |
| Path Text | fx-native-path-text | FONT-TEXT, HOST-MASK-PATH | Styled text on Bezier/circle/line/custom mask path with per-character reveal/jitter; needs fonts and host custom paths. |

### Perspective (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| 3D Camera Tracker | fx-native-3d-camera-tracker | HOST-TRACKING | Background analysis/solve of 3D camera and track points from footage; host-level tracking solver. |
| CC Environment | fx-native-cc-environment | HOST-3D-CAMERA | Maps spherical/light-probe/cross environment viewed through an active host After Effects composition camera; v3 has no host camera transform. |

### Simulation (6)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Mr. Mercury | fx-native-cc-mr-mercury | SIMULATION-STATEFUL | Blob particles split/merge with attraction/influence maps and birth/longevity dynamics over time; needs persistent particle simulation. |
| CC Particle Systems II | fx-native-cc-particle-systems-ii | SIMULATION-STATEFUL | Particle system with birth rate/longevity, per-particle birth-time parameter capture and dynamic physics; stateless per-frame ABI cannot hold particle state. |
| CC Particle World | fx-native-cc-particle-world | SIMULATION-STATEFUL | 3D particle environment with birth/longevity physics, comp-camera linkage and particle history; needs stateful simulation. |
| Foam | fx-native-foam | SIMULATION-STATEFUL | Bubble/foam physics simulation with repulsion, stickiness, viscosity, popping and pre-roll recalc; stateful. |
| Particle Playground | fx-native-particle-playground | SIMULATION-STATEFUL, FONT-TEXT | Large particle simulation with birth/age, property mappers, gravity/repel/wall, layer exploders and text-character particles; stateful plus fonts. |
| Wave World | fx-native-wave-world | SIMULATION-STATEFUL | Finite-difference liquid wave simulation with pre-roll, damping, reflections and ground map; needs persistent grid/PDE state across frames. |

### Text (2)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Numbers | fx-native-numbers | FONT-TEXT | Generates styled numbered/date/timecode text using AE fonts; v3 has no font rasterizer or text layout. |
| Timecode | fx-native-timecode | FONT-TEXT | Draws styled timecode text overlay using AE fonts; no text/font rendering in v3. |

### Time (8)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| CC Force Motion Blur | fx-native-cc-force-motion-blur | HOST-MOTION-BLUR | Blends multiple intermediate subframe renders between previous/next frames; host subframe sampling unavailable. |
| CC Wide Time | fx-native-cc-wide-time | TEMPORAL-FRAME-FETCH | Blends arbitrary Forward/Backward Steps of frames beyond +/-1; v3 only supplies nearest prev/next. |
| Echo | fx-native-echo | TEMPORAL-FRAME-FETCH | Blends frames at Echo Time offset times Number of Echoes beyond nearest prev/next. |
| Pixel Motion Blur | fx-native-pixel-motion-blur | HOST-MOTION-BLUR, OPTICAL-FLOW | Derives motion vectors across frames and synthesizes subframe blur; needs subframe sampling and dense optical flow. |
| Posterize Time | fx-native-posterize-time | HOST-TIME-REMAPPING | Locks layer/upstream stack temporal sampling to a lower frame rate; host time-remapping control, not a pixel operation. |
| Time Difference | fx-native-time-difference | TEMPORAL-FRAME-FETCH | Compares source with a Target layer sampled at a relative Time Offset; needs another layer's frame at another time. |
| Time Displacement | fx-native-time-displacement | TEMPORAL-FRAME-FETCH | Per-pixel time displacement samples source frames up to +/-Max Displacement Time based on map luminance; arbitrary frame fetch needed. |
| Timewarp | fx-native-timewarp | TEMPORAL-FRAME-FETCH, OPTICAL-FLOW | Speed/pixel-motion retiming with optical flow, shutter samples and matte/warp layers across arbitrary frames. |

### Utility (6)

| Effect | Catalog ID | Gaps | Missing capability / note |
| --- | --- | --- | --- |
| Apply Color LUT | fx-native-apply-color-lut | EXTERNAL-DATA | Browses user .3dl/.cube 3D LUT files (up to 64^3 points); v3 has only a 1D 64-entry lut param and no external LUT file datatype. |
| CC Overbrights | fx-native-cc-overbrights | HDR-INPUT | Detects/isolates overbright values above 1.0 in 32-bpc footage; v3 source inputs are RGBA8 and cannot carry HDR values. |
| Color Profile Converter | fx-native-color-profile-converter | ICC-PROFILE | Converts between embedded ICC input/output profiles with rendering intent and black-point compensation; needs ICC/color-management engine. |
| Grow Bounds | fx-native-grow-bounds | OUTPUT-DIMENSIONS | Grows layer buffer for the following effect in the stack; host stack/bounds manipulation and output-size ABI unavailable. |
| HDR Compander | fx-native-hdr-compander | HDR-INPUT | Compresses/expands >1.0 HDR values around LDR effects; requires float source input, v3 inputs are RGBA8. |
| HDR Highlight Compression | fx-native-hdr-highlight-compression | HDR-INPUT | Compresses HDR (>1.0) highlights into the 0-1 range; requires float/HDR input unavailable in v3. |

## 5. Deferred — v3-expressible backlog, not ported in this pass (154)

These effects are **not** missing an SDK feature under v3. They are deferred because this pass focused on a first broad, validated implementation batch; each entry records why it is feasible and what complexity remains.

### Blur & Sharpen (7)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Bilateral Blur | fx-native-bilateral-blur | Edge-aware bilateral gathering via neighborhood loops; feasible, cost scales with radius. |
| Camera Lens Blur | fx-native-camera-lens-blur | Iris-shaped disc blur with highlight bokeh/diffraction and optional depth-map layer; gather loops plus image/map input feasible but expensive. |
| CC Cross Blur | fx-native-cc-cross-blur | Separate X/Y directional blurs combined by transfer mode; expressible with horizontal+vertical passes. |
| CC Radial Blur | fx-native-cc-radial-blur | Zoom/rotate radial blur types around center; expressible with radial sampling loops. |
| CC Vector Blur | fx-native-cc-vector-blur | Blur along vector field derived from map layer with type/property/softness; feasible with image input and loops. |
| Compound Blur | fx-native-compound-blur | Blur radius driven by control-layer luminance; feasible with map input and variable-radius loops. |
| Smart Blur | fx-native-smart-blur | Radius/threshold edge-preserving blur with mode; expressible with neighbor loops. |

### Channel (8)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Arithmetic | fx-native-arithmetic | Per-pixel channel operators (bitwise/arithmetic/threshold/screen) with clip; expressible with math. |
| Blend | fx-native-blend | Blends source with second-layer image input via colorize/tint/darken/lighten/crossfade modes; expressible with extra image input. |
| Calculations | fx-native-calculations | Combines source channel with second-layer channel (invert/opacity/stretch); expressible with extra image input and math. |
| Channel Combiner | fx-native-channel-combiner | Channel extraction/remap and optional second-layer source; expressible with sampling/math and extra image input. |
| Compound Arithmetic | fx-native-compound-arithmetic | Legacy per-pixel arithmetic between layer and second input; expressible with math. |
| Minimax | fx-native-minimax | Neighborhood min/max per channel along direction/radius; expressible with loops (cost grows with radius). |
| Set Matte | fx-native-set-matte | Replaces alpha with channel from matte input (invert/stretch/combine/premultiply); expressible with matte/image input. |
| Solid Composite | fx-native-solid-composite | Solid color behind source with opacity and blend mode; expressible per-pixel. |

### Color Correction (15)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Black & White | fx-native-black-white | Per-color-component grayscale mix with optional tint; expressible per-pixel with math. |
| Broadcast Colors | fx-native-broadcast-colors | Per-pixel RGB/IRE legal-range clipping with key-out views; expressible with v3 math. |
| CC Color Neutralizer | fx-native-cc-color-neutralizer | Shadow/midtone/highlight color unbalance with pinning and blend; expressible per-pixel with math. |
| CC Color Offset | fx-native-cc-color-offset | Per-channel phase rotation with wrap/clamp/soft overflow; expressible with trig/math. |
| CC Kernel | fx-native-cc-kernel | 3x3 convolution kernel with divider/absolute/blend; expressible by sampling neighbors in a pass. |
| Change Color | fx-native-change-color | Per-pixel color-range matching plus HLS transforms and correction-mask view; expressible with math. |
| Change to Color | fx-native-change-to-color | Per-pixel From/To color match with tolerance/softness and HLS change modes; expressible with math. |
| Color Balance | fx-native-color-balance | Per-pixel shadow/midtone/highlight RGB adjustments with luminosity preservation; expressible with math. |
| Colorama | fx-native-colorama | Palette-cycle remap expressible with lut/gradient params and phase math; 64-triangle palette approximated by 64-entry lut. |
| Curves | fx-native-curves | Tone curve mapping expressible via curve params (2-16 points) and curve_eval per channel; approximate vs 256-point editor. |
| Leave Color | fx-native-leave-color | Selective desaturation by color tolerance and RGB/HSB match; expressible per-pixel with math. |
| Levels | fx-native-levels | Per-pixel channel remap with input/output levels, gamma and clipping; expressible with math (individual-controls variant already exists). |
| Lumetri Color | fx-native-lumetri-color | Complex multi-group grading; an approximate subset (RGB/HSL curves, wheels, sliders) fits params/curves, but Lumetri Looks files and full 2D curve editors are not ported. |
| Selective Color | fx-native-selective-color | CMYK process-color adjustments per color range with relative/absolute methods; expressible with math. |
| Video Limiter | fx-native-video-limiter | Per-pixel luma/chroma legal-range clipping; expressible with math. |

### Distort (23)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Bezier Warp | fx-native-bezier-warp | 4-segment boundary Bezier warp with 12 animatable control points; inverse-mapping solve feasible with vec2 params and loops. |
| Bulge | fx-native-bulge | Elliptical bulge distortion with taper and pin-edges; expressible with sampling math. |
| CC Bend It | fx-native-cc-bend-it | Bend between Start/End points with prestart/distort modes; expressible with inverse warp math. |
| CC Bender | fx-native-cc-bender | Bend between two points with Bend/Marilyn/Sharp/Boxer styles; expressible with sampling math. |
| CC Blobbylize | fx-native-cc-blobbylize | Channel-driven blob stencil with softening, cut-away and shading; feasible with map input and own light math (AE Lights mode not linkable). |
| CC Flo Motion | fx-native-cc-flo-motion | Two-knot vortex pull/push with edge tiling and falloff; expressible with loops/math. |
| CC Griddler | fx-native-cc-griddler | Tiled squares with per-tile scale/rotation/cut; expressible with tiling inverse mapping. |
| CC Lens | fx-native-cc-lens | Radial fisheye convergence distortion around center/size; expressible with math. |
| CC Page Turn | fx-native-cc-page-turn | 3D page-curl with fold geometry, lighting and back-page/paper options; complex but deterministic, feasible approximation with extra image input. |
| CC Power Pin | fx-native-cc-power-pin | Four-corner perspective pin with unstretch/expansion; expressible with projective inverse mapping. |
| CC Slant | fx-native-cc-slant | Horizontal skew with floor/baseline/height/set-color; expressible with affine math. |
| CC Smear | fx-native-cc-smear | From/To two-point radial smear with reach/radius; expressible with warp math. |
| CC Split | fx-native-cc-split | Opens a split between two points; expressible with piecewise displacement math. |
| CC Split 2 | fx-native-cc-split-2 | Split with independent side amounts and custom profile curve; expressible with curve param and math. |
| CC Tiler | fx-native-cc-tiler | Scaled repeated source tiling with center and blend; expressible with repeat/mirror sampling. |
| Detail-preserving Upscale | fx-native-detail-preserving-upscale | Complex edge-directed upscale/sharpen algorithm; approximation with multi-pass bicubic plus detail enhancement feasible, scale >100% clipped to layer bounds. |
| Displacement Map | fx-native-displacement-map | Displaces source by map input channel with stretch/tile/wrap options; expressible with extra image input. |
| Magnify | fx-native-magnify | Lens/shape magnification region with soft/scatter scaling and blend; expressible with sampling math (Resize Layer bounds growth clipped). |
| Ripple | fx-native-ripple | Analytic concentric radial wave displacement with wave speed/width/height; expressible with math/time. |
| Spherize | fx-native-spherize | Sphere-wrap distortion with quality-based sampling; expressible with bilinear/bicubic sampling math. |
| Transform | fx-native-transform | 2D anchor/position/rotation/scale/skew/opacity transform via inverse sampling; feasible (independent shutter-angle motion blur needs host subframes). |
| Turbulent Displace | fx-native-turbulent-displace | Fractal-noise-driven displacement with pinning/evolution/cycle; expressible with fbm2 and warped sampling. |
| Warp | fx-native-warp | Predefined analytic warp styles (bend/arc/etc.) expressible with sampling math; underdocumented controls approximated. |

### Generate (12)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| 4-Color Gradient | fx-native-4-color-gradient | Four-point blended color gradient with jitter/opacity/blend mode; expressible per-pixel with noise dither. |
| Advanced Lightning | fx-native-advanced-lightning | Procedural fractal lightning bolt with forking/glow; artistic approximation feasible with hash/fbm and segment loops (alpha-obstacle routing approximate). |
| Beam | fx-native-beam | Procedural beam between start/end with length/time/thickness/colors; expressible with SDF math. |
| CC Light Burst 2.5 | fx-native-cc-light-burst-2-5 | Radial zoom-burst blur with halo alpha/replace color; expressible with radial sampling loops. |
| CC Light Rays | fx-native-cc-light-rays | Radial light streaks with shape/warp softness/color/transfer; expressible with loops/math. |
| CC Light Sweep | fx-native-cc-light-sweep | Linear streak with shape/width and alpha edge emboss; expressible with math and neighbor sampling. |
| CC Threads | fx-native-cc-threads | Interleaved woven-thread pattern with overlap/shadowing/texture; procedural math/noise feasible. |
| Cell Pattern | fx-native-cell-pattern | Cellular/Worley pattern with tiling/disperse/evolution/overflow; expressible with worley2/hash and loops. |
| Ellipse | fx-native-ellipse | Procedural ellipse shape with thickness/softness/colors; expressible with SDF math. |
| Eyedropper Fill | fx-native-eyedropper-fill | Samples local average color around Sample Point and fills layer; feasible with source sampling loops. |
| Fractal | fx-native-fractal | Mandelbrot/Julia per-pixel escape-time with palettes/overlay/oversampling; expressible with while loops and params. |
| Lens Flare | fx-native-lens-flare | Procedural lens flare (flare center/brightness/type/blend); artistic approximation feasible with math/loops. |

### Immersive Video (10)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| VR Blur | fx-native-vr-blur | Spherically aware blur over equirectangular/spherical projection with stereo layout/FOV; feasible with inverse-projection loops. |
| VR Chromatic Aberrations | fx-native-vr-chromatic-aberrations | Spherical per-channel radial scaling from point of interest with falloff; expressible with projection math. |
| VR Color Gradients | fx-native-vr-color-gradients | Spherical multi-point color gradient overlay with blend/opacity; expressible with math. |
| VR De-Noise | fx-native-vr-de-noise | Spherically aware noise reduction with noise type/level; approximation feasible with spherical sampling loops. |
| VR Digital Glitch | fx-native-vr-digital-glitch | Spherical glitch with POI, RGB split, geometry distortion, evolution/noise; procedural approximation feasible with hashes/fbm and transforms. |
| VR Fractal Noise | fx-native-vr-fractal-noise | Spherical fractal noise (4 types, evolution, 3D tilt/pan/roll) blended over footage; expressible with fbm3 evaluated on sphere coordinates. |
| VR Glow | fx-native-vr-glow | Spherical luma-threshold glow with radius/brightness/saturation/tint; feasible with spherical gather loops. |
| VR Plane to Sphere | fx-native-vr-plane-to-sphere | Projects 2D source element into spherical VR view with scale/disparity/feather/rotations; expressible with inverse projection sampling. |
| VR Rotate Sphere | fx-native-vr-rotate-sphere | Rotates spherical view by tilt/pan/roll with layout/FOV; expressible with spherical reprojection. |
| VR Sharpen | fx-native-vr-sharpen | Spherical sharpen of VR footage (0-100); expressible with spherical unsharp mask loops. |

### Keying (9)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | Per-pixel Standard/Ultra spill suppression from key color; expressible with color math. |
| CC Simple Wire Removal | fx-native-cc-simple-wire-removal | Two-point wire removal (fade/displace/mirror/horizontal/prev-next frame); feasible with local sampling and prev/next inputs (Frame Offset beyond +/-1 limited). |
| Color Difference Key | fx-native-color-difference-key | Per-pixel partial-matte A/B color difference keying with black/white/gamma levels; expressible with math. |
| Color Range | fx-native-color-range | Lab/YUV/RGB color-space range keying with fuzziness and min/max per axis; expressible with matrix math. |
| Difference Matte | fx-native-difference-matte | Compares source with difference-layer image input using tolerance/softness/blur; expressible with extra image input and passes. |
| Key Cleaner | fx-native-key-cleaner | Undocumented edge/matte detail recovery keyer post-process; approximate edge-aware matte refinement feasible with loops/passes. |
| Keylight (1.2) | fx-native-keylight-1-2 | Per-pixel color-difference keying with despill/indeterminate result; approximate key/spill math feasible (full undocumented Keylight controls approximated). |
| Linear Color Key | fx-native-linear-color-key | Per-pixel RGB/hue/chroma key with tolerance/softness and keep-colors mode; expressible with math. |
| Unmult | fx-native-unmult | Black/white background unmultiply with levels/softness/color-matting removal and HDR clip; expressible per-pixel. |

### Matte (4)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Matte Choker | fx-native-matte-choker | Iterative choke/spread stages expressible via blur/threshold passes and loops; not ported in this pass. |
| Refine Hard Matte | fx-native-refine-hard-matte | Spatial feather/contrast/shift-edge and edge-color decontamination feasible with passes/loops; temporal Reduce Chatter/Motion Blur only approximable from +/-1 prev/next. |
| Refine Soft Matte | fx-native-refine-soft-matte | Spatial matte refinement and decontamination feasible with passes/loops; chatter/motion-blur temporal refinement only approximable from +/-1 prev/next. |
| Simple Choker | fx-native-simple-choker | Choke/expand via blur and threshold passes is feasible with v3; not ported in this pass. |

### Noise & Grain (12)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Add Grain | fx-native-add-grain | Procedural film-grain synthesis with presets, per-channel/tonal/blend controls and optional matte/mask inputs; feasible with hash/noise and v3 presets. |
| Curl Noise | fx-native-curl-noise | Curl-noise field from own fractal noise or layer/other-layer map input with flow-style output; feasible with fbm/worley gradients and image input. |
| Dust & Scratches | fx-native-dust-scratches | Neighborhood outlier replacement by radius/threshold; expressible with loops. |
| Fractal Noise | fx-native-fractal-noise | Perlin fractal noise types/transform/complexity/sub-settings/evolution/cycle/blend; complex but expressible with fbm2 and loops. |
| Match Grain | fx-native-match-grain | Samples grain from noise-source layer input and synthesizes matched grain; approximation feasible with map input, hash/noise and sampling controls. |
| Median | fx-native-median | Neighborhood median per channel within radius; expressible with selection loops (cost grows with radius). |
| Median (Legacy) | fx-native-median-legacy | Legacy median filter with optional alpha operation; expressible with selection loops. |
| Noise Alpha | fx-native-noise-alpha | Hash noise added to alpha with original-alpha modes/overflow/phase/cycle; expressible. |
| Noise HLS | fx-native-noise-hls | Noise added independently to H/S/L with grain size/phase; expressible with hash/noise and HSL math. |
| Noise HLS Auto | fx-native-noise-hls-auto | Same as Noise HLS with frame-driven animated noise speed; deterministic time-seeded hash noise expressible. |
| Remove Grain | fx-native-remove-grain | Complex statistical grain removal with sampling model, spatial passes and temporal filtering; approximation feasible using passes plus prev/next inputs. |
| Turbulent Noise | fx-native-turbulent-noise | Modern fractal/turbulent noise with types/transform/complexity/evolution/turbulence factor; expressible with fbm2. |

### Obsolete (5)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Basic 3D | fx-native-basic-3d | Legacy swivel/tilt/distance with specular highlight and perspective; expressible with 3D projection math/sampling. |
| Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | Classic separable Gaussian blur with legacy rounding; expressible via horizontal+vertical passes. |
| Lightning | fx-native-lightning | Animated fractal bolt between start/end points with branches/glow/blending; procedural approximation feasible with hash/fbm and loops. |
| Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | Slight vertical blur controlled by Softness; expressible with a vertical pass. |
| Spill Suppressor | fx-native-spill-suppressor | Per-pixel key-color spill suppression (faster/better accuracy); expressible with color math. |

### Perspective (7)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| 3D Glasses | fx-native-3d-glasses | Combines left source and right-view image input with anaglyph/interlace/side-by-side math; feasible with v3 params and sampling. |
| Bevel Alpha | fx-native-bevel-alpha | Alpha-edge bevel lighting via neighborhood sampling loops; feasible with v3. |
| Bevel Edges | fx-native-bevel-edges | Rectangular edge bevel from alpha with lighting direction/height; feasible with passes/loops. |
| CC Cylinder | fx-native-cc-cylinder | Cylinder wrap and shading expressible with sampling math and own light params; host comp-camera view mode not linkable. |
| CC Sphere | fx-native-cc-sphere | Sphere mapping with material shading/reflection map (extra input) feasible with loops/math; no comp camera needed. |
| CC Spotlight | fx-native-cc-spotlight | Projective spotlight/gel layer lighting expressible with sampling math and extra image input. |
| Radial Shadow | fx-native-radial-shadow | Point-light shadow projection through alpha expressible with ray-march loops over source; feasible. |

### Simulation (12)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Card Dance | fx-native-card-dance | Grid cards 3D-transformed by gradient-layer inputs with lighting/camera/corner-pin; complex deterministic card mapping feasible with image inputs/loops. |
| Caustics | fx-native-caustics | Refraction/caustic lighting of bottom layer through water-surface height map and sky layer; feasible approximation with image inputs and gradient/refraction math. |
| CC Ball Action | fx-native-cc-ball-action | Grid of shaded balls with scatter/twist/rotation; feasible per-pixel sphere raycast over grid loops (comp-camera linkage omitted). |
| CC Bubbles | fx-native-cc-bubbles | Animated rising wobbling bubbles with reflection/shading; closed-form hashed particle math feasible. |
| CC Drizzle | fx-native-cc-drizzle | Raindrop ripple rings expanding over lifetime with displacement/height/lighting; time-parametrized hashed ripple math feasible approximation. |
| CC Hair | fx-native-cc-hair | Hair-strand generation from map layer with length/weight/droop and lighting; complex strand rasterization approximation feasible with loops/map input. |
| CC Pixel Polly | fx-native-cc-pixel-polly | Grid shards flying with force/gravity/spin/randomness; analytic rigid motion per shard feasible via loops (z-sort approximation). |
| CC Rainfall | fx-native-cc-rainfall | 3D rain-drop particles with speed/wind/spread and background reflection/refraction of source; closed-form hashed drop raycast feasible approximation. |
| CC Scatterize | fx-native-cc-scatterize | Hash scatter with right/left twist and transfer modes; expressible with displacement loops. |
| CC Snowfall | fx-native-cc-snowfall | Falling flakes with wind/wiggle/flatness and background illumination; closed-form hashed particle math feasible approximation. |
| CC Star Burst | fx-native-cc-star-burst | Grid stars flying toward viewer with speed/phase/scatter/shading; expressible with grid/star math. |
| Shatter | fx-native-shatter | Extruded 3D shards from pattern/map with force spheres, gradient timing, textures and lighting; deterministic analytic motion so approximation feasible but heavy 3D rasterization/z-sort. |

### Stylize (17)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Brush Strokes | fx-native-brush-strokes | Directional randomized brush-stroke scattering on RGB+alpha; feasible with noise and gather loops. |
| Cartoon | fx-native-cartoon | Bilateral smoothing pass + edge-stroke drawing + shading quantization; feasible with multi-pass loops. |
| CC Block Load | fx-native-cc-block-load | Progressive block/pixel reveal from Completion/Scans/Bilinear; expressible with block-index math. |
| CC Burn Film | fx-native-cc-burn-film | Procedural burn/melt film look seeded by Random Seed around center; feasible with noise/math approximation. |
| CC Glass | fx-native-cc-glass | Bump-map layer (image input) lit glass shading with Effect Light or AE Lights; Effect Light mode feasible, AE Lights linkage not available. |
| CC HexTile | fx-native-cc-hextile | Hexagonal tile repetition with fold/tile render modes and smearing; expressible with hex coordinate math. |
| CC Kaleida | fx-native-cc-kaleida | Kaleidoscope tile mirroring with 9 styles and rotation/center; expressible with mirror sampling math. |
| CC Mr. Smoothie | fx-native-cc-mr-smoothie | Gradient between Sample A/B mapped through flow-layer channel with smoothness blur; feasible with image input, passes and sampling. |
| CC Plastic | fx-native-cc-plastic | Bump-map lit plastic shading with cut min/max and dust/specular; Effect Light mode feasible, AE Lights linkage not available. |
| CC RepeTile | fx-native-cc-repetile | 16 tiling/orientation patterns with border blending and expand extents; feasible with sampling math (extents clipped to layer bounds). |
| CC Vignette | fx-native-cc-vignette | Lens vignetting darken/brighten with view angle/center/pin highlights; expressible per-pixel. |
| Contour Paint | fx-native-contour-paint | Edge-flow detection, contour smearing and palette posterization approximation feasible with passes/loops; interactive freehand flow-stroke tools and frame-average palette reduction not representable. |
| Motion Tile | fx-native-motion-tile | Tiled replication with tile/output percentages, mirror/phase; expressible with sampling math (placement motion blur needs host subframes). |
| Roughen Edges | fx-native-roughen-edges | Fractal-noise alpha edge roughening and edge coloring (rusty/roughen/photocopy); feasible with fbm and sampling loops. |
| Scatter | fx-native-scatter | Hash-based pixel scatter within grain region with optional per-frame randomize; expressible. |
| Strobe Light | fx-native-strobe-light | Time/period/duration/probability-driven strobe transparency or channel op; expressible with frame/time and hash. |
| Texturize | fx-native-texturize | Relief texture from texture-layer image input with light direction/contrast/placement; expressible with extra input and neighbor shading. |

### Transition (12)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Card Wipe | fx-native-card-wipe | Grid cards flip in 3D to reveal Back Layer (image input) with camera/corner pins/lights/jitter; complex deterministic card rendering feasible approximation. |
| CC Glass Wipe | fx-native-cc-glass-wipe | Gradient-layer input luminance drives displacement and reveal with softness; expressible with extra image input and loops. |
| CC Grid Wipe | fx-native-cc-grid-wipe | Grid of squares wiped outward by shape (Doors/Radial/Rectangle); expressible with math. |
| CC Image Wipe | fx-native-cc-image-wipe | Wipe follows selectable gradient channel of an image layer input with border softness/invert/blur; expressible. |
| CC Jaws | fx-native-cc-jaws | Tooth-shaped split wipe with four tooth styles; expressible with SDF math. |
| CC Light Wipe | fx-native-cc-light-wipe | Light-shape wipe (Doors/Radial/Rectangular) with color/center/direction/reverse; expressible with math. |
| CC Line Sweep | fx-native-cc-line-sweep | Line-by-line wipe with thickness/slant/direction; expressible with math. |
| CC Radial ScaleWipe | fx-native-cc-radial-scalewipe | Radial scale/fold wipe from center with reverse; expressible with math. |
| CC Scale Wipe | fx-native-cc-scale-wipe | Directional scale/stretch wipe around center; expressible with sampling math. |
| CC Twister | fx-native-cc-twister | Twisting transition revealing Backside layer input with shading; expressible with inverse twist mapping. |
| CC WarpoMatic | fx-native-cc-warpomatic | Reactor-driven (brightness/contrast/local difference) warp transition to reveal layer input; feasible with extra image input, blur passes and warp math. |
| Gradient Wipe | fx-native-gradient-wipe | Gradient-layer input luminance wipe with softness/placement/invert; expressible with extra image input. |

### Utility (1)

| Effect | Catalog ID | Feasibility / deferral note |
| --- | --- | --- |
| Cineon Converter | fx-native-cineon-converter | Cineon log black/white/gamma/rolloff tone conversion expressible with v3 math and rgba32f output. |

## 6. Third-party catalog backlog (858, pending audit)

| Vendor / product context | Effects | Status |
| --- | --- | --- |
| Boris FX Continuum 2027 | 337 | pending audit |
| Boris FX Sapphire 2027 | 298 | pending audit |
| Universe | 103 | pending audit |
| RE:Vision Effects | 21 | pending audit |
| Plugin Everything | 16 | pending audit |
| Rowbyte | 15 | pending audit |
| VFX Suite | 13 | pending audit |
| Trapcode Suite | 12 | pending audit |
| Digital Anarchy | 8 | pending audit |
| Video Copilot | 8 | pending audit |
| Magic Bullet Suite | 8 | pending audit |
| Cycore Systems | 6 | pending audit |
| Mettle | 5 | pending audit |
| FilmConvert | 4 | pending audit |
| Boris FX | 2 | pending audit |
| Motion Boutique | 1 | pending audit |
| Superluminal | 1 | pending audit |

## 7. Host runtime constraints found during validation

These are runtime/platform constraints, not missing effect features:

- **HOST-FUEL-BUDGET (per-frame WASM fuel = 200M):** NinoCut 1.5.1 resets 200,000,000 fuel units per process_v2 call; consumption scales with width x height. Early blur shaders (Gaussian blur +/-3 sigma adaptive tap loops, Glow, Unsharp Mask wide radius, Channel Blur, Fast Box Blur, Mosaic per-pixel averaging) exhausted fuel at 64x64. They were rewritten with fuel-bounded kernels: 5-tap separable Gaussian kernels (weights 0.1353, 0.6065, 1.0, 0.6065, 0.1353 at -2*sigma..+2*sigma), 5-tap first/3-tap later Fast Box iterations, 2x2 stratified Mosaic averaging, 16-direction circular key edge thinning, 17-sample directional blur, 25-sample CC Radial Fast Blur, 32-sample Radial Blur with rotation recurrence, and 4-point CC Radial Fast Blur cap. All 55 plugins pass local install and preset renders at 64x64. At 128x128 most pass, but max-cost presets (e.g. Gaussian Blur strong_20 / Fast Box Blur triple_30) and maximum edge keying settings still exhaust 200M fuel; at HD resolutions even a few bilinear samples per pixel cannot fit. There is no fuel override in the v1.5.1 manifest schema or render CLI; this needs a host/SDK change (per-pixel/adaptive fuel budget or tiled effect invocation) for HD multi-tap effects.
- **Output dimensions:** host ABI renders layer-sized output; effects that grow bounds or change dimensions (Grow Bounds, CC RepeTile expand, Magnify resize, Optics Compensation resize layout) are skipped or implemented within the same frame (documented per effect).
- **HDR input:** source and declared image inputs are RGBA8 premultiplied; rgba32f only applies to passes/output. Effects requiring >1.0 source HDR input remain skipped (HDR-INPUT).
- **External files/fonts/audio/3D/EXR/host tracking/masks/expression controllers:** outside the effect ABI; see gap codes above.

## 8. Rebuild and verification

~~~powershell
Build.exe --dir plugins\<slug> --check --json
Build.exe --dir plugins\<slug> --json
ninocut plugin install plugins\<slug> --version 1.5.1 --json
ninocut render start project.json --output out.png --frame 0 --effect-plugin com.themikudev.mainfx.<slug> --session-id <ID> --json
~~~

See SUITE_STATUS.md for the full validation record (Build.exe check/build, CLI 1.5.1 local install, preset renders, smoke renders, suite manifest).
