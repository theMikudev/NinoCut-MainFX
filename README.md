# NinoCut-MainFX

Official NinoCut effect suite monorepo, built on **NinoCut v1.5.1 / plugin SDK 1.5.1** with the official suite layout (ninocut.plugin-suite/v1 + plugins/<slug>/ ninocut.plugin/v3 projects). Each implemented effect is an independent, sandboxed WebAssembly effect project ported from the After Effects effect ecosystem.

> **Working rule:** implement an effect only when every required control and algorithm can be expressed with the current SDK (with documented bounds where noted). If a missing SDK/host feature, proprietary closed-source algorithm or external dependency blocks it, record the gap in [SDK_GAPS_V3.md](SDK_GAPS_V3.md) and skip it.

## Current status (2026-12-18)

| Metric | Count |
| --- | --- |
| Catalog effects tracked in inventory/effects.json | 1161 |
| Implemented and validated plugins | 186 (5 original + 181 new) |
| Skipped — native AE 27.0.1 | 117 |
| Skipped — third-party catalog | 858 |
| Deferred native backlog | 0 |
| Pending audit | 0 |
| NinoCut SDK / Builder | 1.5.1 |
| Smoke-tested with | NinoCut CLI 1.5.1 (portable) |
| Suite release | v1.2.0 (tag v1.2.0, per-plugin <slug>.wasm assets) |

See [SUITE_STATUS.md](SUITE_STATUS.md) for the full status tables and validation record, [SDK_GAPS_V3.md](SDK_GAPS_V3.md) for the skip/gap report (all skipped native and third-party effects, gap definitions, host constraints), and [SDK_GAPS.md](SDK_GAPS.md) for the historical v1.3 report.

## Layout

~~~text
marketplace.json                 root suite manifest (ninocut.plugin-suite/v1), embeds each v3 plugin manifest exactly
plugins/<slug>/                  marketplace.json (v3), effect.ncut, plugin.wasm, README.md, SKILL.md
inventory/effects.json           machine-readable inventory of all 1,161 catalog effects
SDK_GAPS_V3.md                   SDK 1.5.1 gap/skip report (native + third-party)
SDK_GAPS.md                      historical SDK 1.3.0 gap report
SUITE_STATUS.md                  status tables and validation record
LICENSE                          MIT
~~~

The suite repository requires GitHub topics **NinoCut-marketplace** and **NinoCut-suite** (both set on theMikudev/NinoCut-MainFX); it is the canonical official suite (official: true, suite: true in the NinoCut marketplace index).

## Suite manifest and releases

Root marketplace.json lists every plugin with `asset` (<slug>.wasm), `path` (plugins/<slug>) and the full nested ninocut.plugin/v3 manifest matching plugins/<slug>/marketplace.json exactly. Releases use tags vX.Y.Z and attach one WASM asset per suite entry named <slug>.wasm (not plugin.wasm).

- **Release v1.2.0:** https://github.com/theMikudev/NinoCut-MainFX/releases/tag/v1.2.0
- One-command official suite install (once the marketplace index has refreshed):

~~~powershell
ninocut plugin install-official --dry-run --json
ninocut plugin install-official --version v1.2.0 --json
ninocut plugin marketplace-install NinoCut-MainFX --plugin com.themikudev.mainfx.glow --json
~~~

Local offline install of one nested project:

~~~powershell
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"
ninocut plugin install plugins\glow --version 1.5.1 --json
ninocut plugin enable com.themikudev.mainfx.glow --json
~~~

## Implemented effects (186)

All five original effects (Brightness & Contrast, Posterize, Threshold, Sharpen, Vibrance) kept their plugin IDs and were upgraded to v3 manifests; 181 new effects were added with typed params, presets, SKILL.md and (where needed) extra inputs and multipass shaders.

### Blur & Sharpen (15)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/bilateral_blur | com.themikudev.mainfx.bilateral_blur | Bilateral Blur | fx-native-bilateral-blur | 3 |
| plugins/camera_lens_blur | com.themikudev.mainfx.camera_lens_blur | Camera Lens Blur | fx-native-camera-lens-blur | 13 |
| plugins/cc_cross_blur | com.themikudev.mainfx.cc_cross_blur | CC Cross Blur | fx-native-cc-cross-blur | 4 |
| plugins/cc_radial_blur | com.themikudev.mainfx.cc_radial_blur | CC Radial Blur | fx-native-cc-radial-blur | 4 |
| plugins/cc_radial_fast_blur | com.themikudev.mainfx.cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | 3 |
| plugins/cc_vector_blur | com.themikudev.mainfx.cc_vector_blur | CC Vector Blur | fx-native-cc-vector-blur | 6 |
| plugins/channel_blur | com.themikudev.mainfx.channel_blur | Channel Blur | fx-native-channel-blur | 6 |
| plugins/compound_blur | com.themikudev.mainfx.compound_blur | Compound Blur | fx-native-compound-blur | 3 |
| plugins/directional_blur | com.themikudev.mainfx.directional_blur | Directional Blur | fx-native-directional-blur | 2 |
| plugins/fast_box_blur | com.themikudev.mainfx.fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | 4 |
| plugins/gaussian_blur | com.themikudev.mainfx.gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | 3 |
| plugins/radial_blur | com.themikudev.mainfx.radial_blur | Radial Blur | fx-native-radial-blur | 4 |
| plugins/sharpen | com.themikudev.mainfx.sharpen | Sharpen | fx-native-sharpen | 1 |
| plugins/smart_blur | com.themikudev.mainfx.smart_blur | Smart Blur | fx-native-smart-blur | 3 |
| plugins/unsharp_mask | com.themikudev.mainfx.unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | 3 |

### Channel (12)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/arithmetic | com.themikudev.mainfx.arithmetic | Arithmetic | fx-native-arithmetic | 5 |
| plugins/blend | com.themikudev.mainfx.blend | Blend | fx-native-blend | 3 |
| plugins/calculations | com.themikudev.mainfx.calculations | Calculations | fx-native-calculations | 8 |
| plugins/channel_combiner | com.themikudev.mainfx.channel_combiner | Channel Combiner | fx-native-channel-combiner | 5 |
| plugins/compound_arithmetic | com.themikudev.mainfx.compound_arithmetic | Compound Arithmetic | fx-native-compound-arithmetic | 5 |
| plugins/invert | com.themikudev.mainfx.invert | Invert | fx-native-invert | 2 |
| plugins/minimax | com.themikudev.mainfx.minimax | Minimax | fx-native-minimax | 3 |
| plugins/remove_color_matte | com.themikudev.mainfx.remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | 2 |
| plugins/set_channels | com.themikudev.mainfx.set_channels | Set Channels | fx-native-set-channels | 8 |
| plugins/set_matte | com.themikudev.mainfx.set_matte | Set Matte | fx-native-set-matte | 5 |
| plugins/shift_channels | com.themikudev.mainfx.shift_channels | Shift Channels | fx-native-shift-channels | 4 |
| plugins/solid_composite | com.themikudev.mainfx.solid_composite | Solid Composite | fx-native-solid-composite | 4 |

### Color Correction (26)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/black_white | com.themikudev.mainfx.black_white | Black & White | fx-native-black-white | 8 |
| plugins/brightness_contrast | com.themikudev.mainfx.brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | 2 |
| plugins/broadcast_colors | com.themikudev.mainfx.broadcast_colors | Broadcast Colors | fx-native-broadcast-colors | 3 |
| plugins/cc_color_neutralizer | com.themikudev.mainfx.cc_color_neutralizer | CC Color Neutralizer | fx-native-cc-color-neutralizer | 17 |
| plugins/cc_color_offset | com.themikudev.mainfx.cc_color_offset | CC Color Offset | fx-native-cc-color-offset | 4 |
| plugins/cc_kernel | com.themikudev.mainfx.cc_kernel | CC Kernel | fx-native-cc-kernel | 12 |
| plugins/cc_toner | com.themikudev.mainfx.cc_toner | CC Toner | fx-native-cc-toner | 7 |
| plugins/change_color | com.themikudev.mainfx.change_color | Change Color | fx-native-change-color | 9 |
| plugins/change_to_color | com.themikudev.mainfx.change_to_color | Change to Color | fx-native-change-to-color | 10 |
| plugins/channel_mixer | com.themikudev.mainfx.channel_mixer | Channel Mixer | fx-native-channel-mixer | 13 |
| plugins/color_balance | com.themikudev.mainfx.color_balance | Color Balance | fx-native-color-balance | 10 |
| plugins/color_balance_hls | com.themikudev.mainfx.color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | 3 |
| plugins/colorama | com.themikudev.mainfx.colorama | Colorama | fx-native-colorama | 17 |
| plugins/curves | com.themikudev.mainfx.curves | Curves | fx-native-curves | 4 |
| plugins/exposure | com.themikudev.mainfx.exposure | Exposure | fx-native-exposure | 13 |
| plugins/gamma_pedestal_gain | com.themikudev.mainfx.gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | 13 |
| plugins/hue_saturation | com.themikudev.mainfx.hue_saturation | Hue/Saturation | fx-native-hue-saturation | 25 |
| plugins/leave_color | com.themikudev.mainfx.leave_color | Leave Color | fx-native-leave-color | 5 |
| plugins/levels | com.themikudev.mainfx.levels | Levels | fx-native-levels | 8 |
| plugins/levels_individual_controls | com.themikudev.mainfx.levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | 27 |
| plugins/photo_filter | com.themikudev.mainfx.photo_filter | Photo Filter | fx-native-photo-filter | 4 |
| plugins/selective_color | com.themikudev.mainfx.selective_color | Selective Color | fx-native-selective-color | 6 |
| plugins/tint | com.themikudev.mainfx.tint | Tint | fx-native-tint | 4 |
| plugins/tritone | com.themikudev.mainfx.tritone | Tritone | fx-native-tritone | 4 |
| plugins/vibrance | com.themikudev.mainfx.vibrance | Vibrance | fx-native-vibrance | 2 |
| plugins/video_limiter | com.themikudev.mainfx.video_limiter | Video Limiter | fx-native-video-limiter | 6 |

### Distort (28)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/bezier_warp | com.themikudev.mainfx.bezier_warp | Bezier Warp | fx-native-bezier-warp | 12 |
| plugins/bulge | com.themikudev.mainfx.bulge | Bulge | fx-native-bulge | 6 |
| plugins/cc_bend_it | com.themikudev.mainfx.cc_bend_it | CC Bend It | fx-native-cc-bend-it | 5 |
| plugins/cc_bender | com.themikudev.mainfx.cc_bender | CC Bender | fx-native-cc-bender | 5 |
| plugins/cc_blobbylize | com.themikudev.mainfx.cc_blobbylize | CC Blobbylize | fx-native-cc-blobbylize | 15 |
| plugins/cc_flo_motion | com.themikudev.mainfx.cc_flo_motion | CC Flo Motion | fx-native-cc-flo-motion | 8 |
| plugins/cc_griddler | com.themikudev.mainfx.cc_griddler | CC Griddler | fx-native-cc-griddler | 5 |
| plugins/cc_lens | com.themikudev.mainfx.cc_lens | CC Lens | fx-native-cc-lens | 3 |
| plugins/cc_page_turn | com.themikudev.mainfx.cc_page_turn | CC Page Turn | fx-native-cc-page-turn | 9 |
| plugins/cc_power_pin | com.themikudev.mainfx.cc_power_pin | CC Power Pin | fx-native-cc-power-pin | 10 |
| plugins/cc_slant | com.themikudev.mainfx.cc_slant | CC Slant | fx-native-cc-slant | 6 |
| plugins/cc_smear | com.themikudev.mainfx.cc_smear | CC Smear | fx-native-cc-smear | 4 |
| plugins/cc_split | com.themikudev.mainfx.cc_split | CC Split | fx-native-cc-split | 3 |
| plugins/cc_split_2 | com.themikudev.mainfx.cc_split_2 | CC Split 2 | fx-native-cc-split-2 | 6 |
| plugins/cc_tiler | com.themikudev.mainfx.cc_tiler | CC Tiler | fx-native-cc-tiler | 3 |
| plugins/corner_pin | com.themikudev.mainfx.corner_pin | Corner Pin | fx-native-corner-pin | 4 |
| plugins/displacement_map | com.themikudev.mainfx.displacement_map | Displacement Map | fx-native-displacement-map | 5 |
| plugins/magnify | com.themikudev.mainfx.magnify | Magnify | fx-native-magnify | 10 |
| plugins/mirror | com.themikudev.mainfx.mirror | Mirror | fx-native-mirror | 2 |
| plugins/offset | com.themikudev.mainfx.offset | Offset | fx-native-offset | 2 |
| plugins/optics_compensation | com.themikudev.mainfx.optics_compensation | Optics Compensation | fx-native-optics-compensation | 6 |
| plugins/polar_coordinates | com.themikudev.mainfx.polar_coordinates | Polar Coordinates | fx-native-polar-coordinates | 2 |
| plugins/ripple | com.themikudev.mainfx.ripple | Ripple | fx-native-ripple | 7 |
| plugins/spherize | com.themikudev.mainfx.spherize | Spherize | fx-native-spherize | 3 |
| plugins/turbulent_displace | com.themikudev.mainfx.turbulent_displace | Turbulent Displace | fx-native-turbulent-displace | 11 |
| plugins/twirl | com.themikudev.mainfx.twirl | Twirl | fx-native-twirl | 3 |
| plugins/warp | com.themikudev.mainfx.warp | Warp | fx-native-warp | 9 |
| plugins/wave_warp | com.themikudev.mainfx.wave_warp | Wave Warp | fx-native-wave-warp | 8 |

### Generate (16)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/4_color_gradient | com.themikudev.mainfx.4_color_gradient | 4-Color Gradient | fx-native-4-color-gradient | 12 |
| plugins/advanced_lightning | com.themikudev.mainfx.advanced_lightning | Advanced Lightning | fx-native-advanced-lightning | 26 |
| plugins/beam | com.themikudev.mainfx.beam | Beam | fx-native-beam | 10 |
| plugins/cc_light_burst_2_5 | com.themikudev.mainfx.cc_light_burst_2_5 | CC Light Burst 2.5 | fx-native-cc-light-burst-2-5 | 7 |
| plugins/cc_light_rays | com.themikudev.mainfx.cc_light_rays | CC Light Rays | fx-native-cc-light-rays | 10 |
| plugins/cc_light_sweep | com.themikudev.mainfx.cc_light_sweep | CC Light Sweep | fx-native-cc-light-sweep | 9 |
| plugins/cc_threads | com.themikudev.mainfx.cc_threads | CC Threads | fx-native-cc-threads | 8 |
| plugins/cell_pattern | com.themikudev.mainfx.cell_pattern | Cell Pattern | fx-native-cell-pattern | 16 |
| plugins/checkerboard | com.themikudev.mainfx.checkerboard | Checkerboard | fx-native-checkerboard | 9 |
| plugins/circle | com.themikudev.mainfx.circle | Circle | fx-native-circle | 8 |
| plugins/ellipse | com.themikudev.mainfx.ellipse | Ellipse | fx-native-ellipse | 9 |
| plugins/eyedropper_fill | com.themikudev.mainfx.eyedropper_fill | Eyedropper Fill | fx-native-eyedropper-fill | 5 |
| plugins/fractal | com.themikudev.mainfx.fractal | Fractal | fx-native-fractal | 18 |
| plugins/gradient_ramp | com.themikudev.mainfx.gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | 7 |
| plugins/grid | com.themikudev.mainfx.grid | Grid | fx-native-grid | 11 |
| plugins/lens_flare | com.themikudev.mainfx.lens_flare | Lens Flare | fx-native-lens-flare | 19 |

### Immersive Video (10)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/vr_blur | com.themikudev.mainfx.vr_blur | VR Blur | fx-native-vr-blur | 4 |
| plugins/vr_chromatic_aberrations | com.themikudev.mainfx.vr_chromatic_aberrations | VR Chromatic Aberrations | fx-native-vr-chromatic-aberrations | 9 |
| plugins/vr_color_gradients | com.themikudev.mainfx.vr_color_gradients | VR Color Gradients | fx-native-vr-color-gradients | 16 |
| plugins/vr_de_noise | com.themikudev.mainfx.vr_de_noise | VR De-Noise | fx-native-vr-de-noise | 5 |
| plugins/vr_digital_glitch | com.themikudev.mainfx.vr_digital_glitch | VR Digital Glitch | fx-native-vr-digital-glitch | 30 |
| plugins/vr_fractal_noise | com.themikudev.mainfx.vr_fractal_noise | VR Fractal Noise | fx-native-vr-fractal-noise | 21 |
| plugins/vr_glow | com.themikudev.mainfx.vr_glow | VR Glow | fx-native-vr-glow | 9 |
| plugins/vr_plane_to_sphere | com.themikudev.mainfx.vr_plane_to_sphere | VR Plane to Sphere | fx-native-vr-plane-to-sphere | 12 |
| plugins/vr_rotate_sphere | com.themikudev.mainfx.vr_rotate_sphere | VR Rotate Sphere | fx-native-vr-rotate-sphere | 7 |
| plugins/vr_sharpen | com.themikudev.mainfx.vr_sharpen | VR Sharpen | fx-native-vr-sharpen | 4 |

### Keying (8)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | com.themikudev.mainfx.advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | 3 |
| plugins/cc_simple_wire_removal | com.themikudev.mainfx.cc_simple_wire_removal | CC Simple Wire Removal | fx-native-cc-simple-wire-removal | 7 |
| plugins/color_difference_key | com.themikudev.mainfx.color_difference_key | Color Difference Key | fx-native-color-difference-key | 11 |
| plugins/color_range | com.themikudev.mainfx.color_range | Color Range | fx-native-color-range | 11 |
| plugins/difference_matte | com.themikudev.mainfx.difference_matte | Difference Matte | fx-native-difference-matte | 5 |
| plugins/extract | com.themikudev.mainfx.extract | Extract | fx-native-extract | 5 |
| plugins/linear_color_key | com.themikudev.mainfx.linear_color_key | Linear Color Key | fx-native-linear-color-key | 6 |
| plugins/unmult | com.themikudev.mainfx.unmult | Unmult | fx-native-unmult | 6 |

### Matte (2)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/matte_choker | com.themikudev.mainfx.matte_choker | Matte Choker | fx-native-matte-choker | 8 |
| plugins/simple_choker | com.themikudev.mainfx.simple_choker | Simple Choker | fx-native-simple-choker | 2 |

### Noise & Grain (12)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/add_grain | com.themikudev.mainfx.add_grain | Add Grain | fx-native-add-grain | 34 |
| plugins/curl_noise | com.themikudev.mainfx.curl_noise | Curl Noise | fx-native-curl-noise | 29 |
| plugins/dust_and_scratches | com.themikudev.mainfx.dust_and_scratches | Dust & Scratches | fx-native-dust-scratches | 2 |
| plugins/fractal_noise | com.themikudev.mainfx.fractal_noise | Fractal Noise | fx-native-fractal-noise | 25 |
| plugins/match_grain | com.themikudev.mainfx.match_grain | Match Grain | fx-native-match-grain | 36 |
| plugins/median | com.themikudev.mainfx.median | Median | fx-native-median | 1 |
| plugins/median_legacy | com.themikudev.mainfx.median_legacy | Median (Legacy) | fx-native-median-legacy | 2 |
| plugins/noise | com.themikudev.mainfx.noise | Noise | fx-native-noise | 3 |
| plugins/noise_alpha | com.themikudev.mainfx.noise_alpha | Noise Alpha | fx-native-noise-alpha | 8 |
| plugins/noise_hls | com.themikudev.mainfx.noise_hls | Noise HLS | fx-native-noise-hls | 6 |
| plugins/noise_hls_auto | com.themikudev.mainfx.noise_hls_auto | Noise HLS Auto | fx-native-noise-hls-auto | 6 |
| plugins/turbulent_noise | com.themikudev.mainfx.turbulent_noise | Turbulent Noise | fx-native-turbulent-noise | 21 |

### Obsolete (8)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/basic_3d | com.themikudev.mainfx.basic_3d | Basic 3D | fx-native-basic-3d | 5 |
| plugins/color_key | com.themikudev.mainfx.color_key | Color Key | fx-native-color-key | 4 |
| plugins/fast_blur | com.themikudev.mainfx.fast_blur | Fast Blur | fx-native-fast-blur | 3 |
| plugins/gaussian_blur_legacy | com.themikudev.mainfx.gaussian_blur_legacy | Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | 3 |
| plugins/lightning | com.themikudev.mainfx.lightning | Lightning | fx-native-lightning | 26 |
| plugins/luma_key | com.themikudev.mainfx.luma_key | Luma Key | fx-native-luma-key | 5 |
| plugins/reduce_interlace_flicker | com.themikudev.mainfx.reduce_interlace_flicker | Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | 1 |
| plugins/spill_suppressor | com.themikudev.mainfx.spill_suppressor | Spill Suppressor | fx-native-spill-suppressor | 4 |

### Perspective (8)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/3d_glasses | com.themikudev.mainfx.3d_glasses | 3D Glasses | fx-native-3d-glasses | 6 |
| plugins/bevel_alpha | com.themikudev.mainfx.bevel_alpha | Bevel Alpha | fx-native-bevel-alpha | 7 |
| plugins/bevel_edges | com.themikudev.mainfx.bevel_edges | Bevel Edges | fx-native-bevel-edges | 7 |
| plugins/cc_cylinder | com.themikudev.mainfx.cc_cylinder | CC Cylinder | fx-native-cc-cylinder | 17 |
| plugins/cc_sphere | com.themikudev.mainfx.cc_sphere | CC Sphere | fx-native-cc-sphere | 18 |
| plugins/cc_spotlight | com.themikudev.mainfx.cc_spotlight | CC Spotlight | fx-native-cc-spotlight | 9 |
| plugins/drop_shadow | com.themikudev.mainfx.drop_shadow | Drop Shadow | fx-native-drop-shadow | 6 |
| plugins/radial_shadow | com.themikudev.mainfx.radial_shadow | Radial Shadow | fx-native-radial-shadow | 9 |

### Stylize (23)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/cc_block_load | com.themikudev.mainfx.cc_block_load | CC Block Load | fx-native-cc-block-load | 4 |
| plugins/cc_burn_film | com.themikudev.mainfx.cc_burn_film | CC Burn Film | fx-native-cc-burn-film | 9 |
| plugins/cc_glass | com.themikudev.mainfx.cc_glass | CC Glass | fx-native-cc-glass | 16 |
| plugins/cc_hextile | com.themikudev.mainfx.cc_hextile | CC HexTile | fx-native-cc-hextile | 6 |
| plugins/cc_kaleida | com.themikudev.mainfx.cc_kaleida | CC Kaleida | fx-native-cc-kaleida | 5 |
| plugins/cc_mr_smoothie | com.themikudev.mainfx.cc_mr_smoothie | CC Mr. Smoothie | fx-native-cc-mr-smoothie | 6 |
| plugins/cc_plastic | com.themikudev.mainfx.cc_plastic | CC Plastic | fx-native-cc-plastic | 19 |
| plugins/cc_repetile | com.themikudev.mainfx.cc_repetile | CC RepeTile | fx-native-cc-repetile | 6 |
| plugins/cc_threshold | com.themikudev.mainfx.cc_threshold | CC Threshold | fx-native-cc-threshold | 4 |
| plugins/cc_threshold_rgb | com.themikudev.mainfx.cc_threshold_rgb | CC Threshold RGB | fx-native-cc-threshold-rgb | 7 |
| plugins/cc_vignette | com.themikudev.mainfx.cc_vignette | CC Vignette | fx-native-cc-vignette | 4 |
| plugins/color_emboss | com.themikudev.mainfx.color_emboss | Color Emboss | fx-native-color-emboss | 4 |
| plugins/emboss | com.themikudev.mainfx.emboss | Emboss | fx-native-emboss | 4 |
| plugins/find_edges | com.themikudev.mainfx.find_edges | Find Edges | fx-native-find-edges | 2 |
| plugins/glow | com.themikudev.mainfx.glow | Glow | fx-native-glow | 14 |
| plugins/mosaic | com.themikudev.mainfx.mosaic | Mosaic | fx-native-mosaic | 3 |
| plugins/motion_tile | com.themikudev.mainfx.motion_tile | Motion Tile | fx-native-motion-tile | 8 |
| plugins/posterize | com.themikudev.mainfx.posterize | Posterize | fx-native-posterize | 1 |
| plugins/roughen_edges | com.themikudev.mainfx.roughen_edges | Roughen Edges | fx-native-roughen-edges | 15 |
| plugins/scatter | com.themikudev.mainfx.scatter | Scatter | fx-native-scatter | 4 |
| plugins/strobe_light | com.themikudev.mainfx.strobe_light | Strobe Light | fx-native-strobe-light | 8 |
| plugins/texturize | com.themikudev.mainfx.texturize | Texturize | fx-native-texturize | 4 |
| plugins/threshold | com.themikudev.mainfx.threshold | Threshold | fx-native-threshold | 1 |

### Transition (17)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/block_dissolve | com.themikudev.mainfx.block_dissolve | Block Dissolve | fx-native-block-dissolve | 3 |
| plugins/card_wipe | com.themikudev.mainfx.card_wipe | Card Wipe | fx-native-card-wipe | 15 |
| plugins/cc_glass_wipe | com.themikudev.mainfx.cc_glass_wipe | CC Glass Wipe | fx-native-cc-glass-wipe | 3 |
| plugins/cc_grid_wipe | com.themikudev.mainfx.cc_grid_wipe | CC Grid Wipe | fx-native-cc-grid-wipe | 7 |
| plugins/cc_image_wipe | com.themikudev.mainfx.cc_image_wipe | CC Image Wipe | fx-native-cc-image-wipe | 6 |
| plugins/cc_jaws | com.themikudev.mainfx.cc_jaws | CC Jaws | fx-native-cc-jaws | 7 |
| plugins/cc_light_wipe | com.themikudev.mainfx.cc_light_wipe | CC Light Wipe | fx-native-cc-light-wipe | 8 |
| plugins/cc_line_sweep | com.themikudev.mainfx.cc_line_sweep | CC Line Sweep | fx-native-cc-line-sweep | 5 |
| plugins/cc_radial_scalewipe | com.themikudev.mainfx.cc_radial_scalewipe | CC Radial ScaleWipe | fx-native-cc-radial-scalewipe | 3 |
| plugins/cc_scale_wipe | com.themikudev.mainfx.cc_scale_wipe | CC Scale Wipe | fx-native-cc-scale-wipe | 3 |
| plugins/cc_twister | com.themikudev.mainfx.cc_twister | CC Twister | fx-native-cc-twister | 8 |
| plugins/cc_warpomatic | com.themikudev.mainfx.cc_warpomatic | CC WarpoMatic | fx-native-cc-warpomatic | 6 |
| plugins/gradient_wipe | com.themikudev.mainfx.gradient_wipe | Gradient Wipe | fx-native-gradient-wipe | 6 |
| plugins/iris_wipe | com.themikudev.mainfx.iris_wipe | Iris Wipe | fx-native-iris-wipe | 5 |
| plugins/linear_wipe | com.themikudev.mainfx.linear_wipe | Linear Wipe | fx-native-linear-wipe | 3 |
| plugins/radial_wipe | com.themikudev.mainfx.radial_wipe | Radial Wipe | fx-native-radial-wipe | 5 |
| plugins/venetian_blinds | com.themikudev.mainfx.venetian_blinds | Venetian Blinds | fx-native-venetian-blinds | 3 |

### Utility (1)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/cineon_converter | com.themikudev.mainfx.cineon_converter | Cineon Converter | fx-native-cineon-converter | 7 |

Every plugin has a README.md with exact semantics, formulas, alpha handling and documented limits, and a SKILL.md skill. Extra image inputs are supplied with `--effect-input NAME=PATH` (for example transitions use `to=shot2.png`); required inputs are declared in each manifest.

## Build

Requirements: SDK 1.5.1 (Build.exe from NinoCut-1.5.1-plugin-sdk.zip); optional NinoCut CLI 1.5.1 for local testing. The SDK builder is self-contained (no Rust toolchain or network needed).

~~~powershell
$sdk = "D:\path\to\NinoCut-1.5.1-plugin-sdk"
foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --check --json
  & "$sdk\Build.exe" --dir $d.FullName --json
}
# Release assets named per suite manifest
New-Item -ItemType Directory -Force dist | Out-Null
foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --out "dist\$($d.Name).wasm" --json
}
~~~

The committed plugin.wasm files were produced by Build.exe 1.5.1 from the effect.ncut sources in this repository.

## Local render test

~~~powershell
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"
$cli = "D:\path\to\NinoCut-Portable.exe"
& $cli plugin install plugins\glow --version 1.5.1 --json
& $cli plugin enable com.themikudev.mainfx.glow --json
& $cli render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.glow --effect-preset soft_bloom `
  --session-id <ID> --json
~~~

## Verification record (this build)

- SDK Build.exe 1.5.1 --check --json: **186/186 ok**, diagnostics empty.
- SDK Build.exe 1.5.1 build --json: **186/186 ok**.
- NinoCut CLI 1.5.1 local install: **186/186 installed, 186 enabled** (isolated NINOCUT_PLUGIN_ROOT).
- Preset/default renders at 64x64: **1130/1130 ok**; smoke renders: **186/186 ok**.
- Parallel CLI validation: 1,316 renders (1,130 named presets + 186 default-parameter runs) across 12 isolated sessions at 64x64, frame 0: 1,316/1,316 ok, 0 failures; all 1,316 output PNGs decode successfully as 64x64.
- Keyframed parameter test: glow with glow_intensity keyframes (frame 0 = 1.0, frame 30 = 2.0, ease) rendered at frame 15 ok.
- Extra image input plumbing: 35 required inputs and all image/matte/map inputs supplied via --effect-input; two-input transitions, map-driven effects, and required-input error paths tested.
- Plugin skills: NinoCut CLI 1.5.1 --get-skills --dir skills-v151-final --json wrote 195 SKILL.md files (bundled + plugin skills).
- Catalog completion: 1,161 = 186 implemented native + 117 skipped native + 858 skipped third-party; 0 deferred, 0 pending. Third-party audit: Sapphire 298/298, Continuum/BorisFX/Cycore 345/345, remaining vendors 215/215, all with per-entry gap codes and notes.
- Suite manifest: 186 entries, unique ids, assets <slug>.wasm, paths plugins/<slug>, nested manifests strictly equal to plugins/<slug>/marketplace.json; 186 release assets built with Build.exe --out match committed plugin.wasm SHA-256 hashes.
- NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call which scales with frame size; all 1,316 preset/default renders pass at 64x64, but maximum-cost multi-tap/iterative effects can exhaust fuel at higher resolutions (see SDK_GAPS_V3.md section 7).

## Host fuel budget note

NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call; consumption scales with frame size. Heavy shaders use fuel-bounded kernels and all preset/default renders pass at 64x64, but maximum-cost multi-tap/iterative effects can still exhaust fuel at 128x128 and above. This is a host/SDK constraint tracked in [SDK_GAPS_V3.md](SDK_GAPS_V3.md) section 7 (HOST-FUEL-BUDGET).

## License

MIT. Original NinoCut DSL v3 implementations; After Effects names are referenced only for compatibility/porting documentation.
