# NinoCut-MainFX

Official NinoCut effect suite monorepo, rebuilt on **NinoCut v1.5.1 / plugin SDK 1.5.1** with the official suite layout (ninocut.plugin-suite/v1 + plugins/<slug>/ ninocut.plugin/v3 projects). Each effect is an independent, sandboxed WebAssembly effect project ported from the After Effects effect ecosystem.

> **Working rule:** implement an After Effects effect only when every required control and algorithm can be expressed with the current SDK (with documented bounds where noted). If a missing SDK/host feature blocks an effect, record it in [SDK_GAPS_V3.md](SDK_GAPS_V3.md) and skip it. If an effect is expressible with v3 but not yet ported, it is listed there as deferred.

## Current status (2026-12-18)

| Metric | Count |
| --- | --- |
| Catalog effects tracked in inventory/effects.json | 1161 |
| Implemented and validated plugins | 105 (5 upgraded + 100 new) |
| Native AE 27.0.1 skipped — missing SDK/host capability | 94 |
| Native AE 27.0.1 deferred — v3-expressible backlog | 104 |
| Third-party catalog effects pending audit | 858 |
| NinoCut SDK / Builder | 1.5.1 |
| Smoke-tested with | NinoCut CLI 1.5.1 (portable) |
| Suite release | v1.1.0 (tag v1.1.0, per-plugin <slug>.wasm assets) |

See [SUITE_STATUS.md](SUITE_STATUS.md) for the full status tables and validation record, [SDK_GAPS_V3.md](SDK_GAPS_V3.md) for the new skip/gap report (what is still blocked and what is deferred), and [SDK_GAPS.md](SDK_GAPS.md) for the historical v1.3 report.

## Layout

~~~text
marketplace.json                 root suite manifest (ninocut.plugin-suite/v1), embeds each v3 plugin manifest exactly
plugins/
  <slug>/
    marketplace.json             per-plugin ninocut.plugin/v3 manifest
    effect.ncut                  DSL v3 shader source
    plugin.wasm                  built with SDK 1.5.1
    README.md                    exact behavior, formulas, parameters, AE reference, limits
    SKILL.md                     plugin skill delivered by NinoCut --get-skills
inventory/
  effects.json                   machine-readable inventory of all 1,161 catalog effects (v2 schema)
SDK_GAPS_V3.md                   new SDK 1.5.1 gap/skip report (blocked + deferred)
SDK_GAPS.md                      historical SDK 1.3.0 gap report
SUITE_STATUS.md                  implemented/skipped/deferred tables and validation record
LICENSE                          MIT
~~~

The suite repository requires GitHub topics **NinoCut-marketplace** and **NinoCut-suite** (both set on theMikudev/NinoCut-MainFX); the repository is the canonical official suite (official: true, suite: true in the NinoCut marketplace index).

## Suite manifest and releases

Root marketplace.json lists every plugin with `asset` (<slug>.wasm), `path` (plugins/<slug>) and the full nested ninocut.plugin/v3 manifest matching plugins/<slug>/marketplace.json exactly. Releases use tags vX.Y.Z and attach one WASM asset per suite entry named <slug>.wasm (not plugin.wasm).

- **Release v1.1.0:** https://github.com/theMikudev/NinoCut-MainFX/releases/tag/v1.1.0
- One-command official suite install (once the marketplace index has refreshed):

~~~powershell
ninocut plugin install-official --dry-run --json
ninocut plugin install-official --json
ninocut plugin marketplace-install NinoCut-MainFX --plugin com.themikudev.mainfx.glow --json
~~~

Local offline install of a single nested project still works:

~~~powershell
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"
ninocut plugin install plugins\glow --version 1.5.1 --json
ninocut plugin enable com.themikudev.mainfx.glow --json
~~~

## Implemented effects (105)

All five original effects (Brightness & Contrast, Posterize, Threshold, Sharpen, Vibrance) kept their plugin IDs and were upgraded to v3 manifests; 100 new effects were added with typed params, presets, SKILL.md and (where needed) extra inputs and multipass shaders.

### Blur & Sharpen (9)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/cc_cross_blur | com.themikudev.mainfx.cc_cross_blur | CC Cross Blur | fx-native-cc-cross-blur | 4 |
| plugins/cc_radial_fast_blur | com.themikudev.mainfx.cc_radial_fast_blur | CC Radial Fast Blur | fx-native-cc-radial-fast-blur | 3 |
| plugins/channel_blur | com.themikudev.mainfx.channel_blur | Channel Blur | fx-native-channel-blur | 6 |
| plugins/directional_blur | com.themikudev.mainfx.directional_blur | Directional Blur | fx-native-directional-blur | 2 |
| plugins/fast_box_blur | com.themikudev.mainfx.fast_box_blur | Fast Box Blur | fx-native-fast-box-blur | 4 |
| plugins/gaussian_blur | com.themikudev.mainfx.gaussian_blur | Gaussian Blur | fx-native-gaussian-blur | 3 |
| plugins/radial_blur | com.themikudev.mainfx.radial_blur | Radial Blur | fx-native-radial-blur | 4 |
| plugins/sharpen | com.themikudev.mainfx.sharpen | Sharpen | fx-native-sharpen | 1 |
| plugins/unsharp_mask | com.themikudev.mainfx.unsharp_mask | Unsharp Mask | fx-native-unsharp-mask | 3 |

### Channel (9)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/arithmetic | com.themikudev.mainfx.arithmetic | Arithmetic | fx-native-arithmetic | 5 |
| plugins/blend | com.themikudev.mainfx.blend | Blend | fx-native-blend | 3 |
| plugins/invert | com.themikudev.mainfx.invert | Invert | fx-native-invert | 2 |
| plugins/minimax | com.themikudev.mainfx.minimax | Minimax | fx-native-minimax | 3 |
| plugins/remove_color_matte | com.themikudev.mainfx.remove_color_matte | Remove Color Matting | fx-native-remove-color-matting | 2 |
| plugins/set_channels | com.themikudev.mainfx.set_channels | Set Channels | fx-native-set-channels | 8 |
| plugins/set_matte | com.themikudev.mainfx.set_matte | Set Matte | fx-native-set-matte | 5 |
| plugins/shift_channels | com.themikudev.mainfx.shift_channels | Shift Channels | fx-native-shift-channels | 4 |
| plugins/solid_composite | com.themikudev.mainfx.solid_composite | Solid Composite | fx-native-solid-composite | 4 |

### Color Correction (22)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/black_white | com.themikudev.mainfx.black_white | Black & White | fx-native-black-white | 8 |
| plugins/brightness_contrast | com.themikudev.mainfx.brightness_contrast | Brightness & Contrast | fx-native-brightness-contrast | 2 |
| plugins/broadcast_colors | com.themikudev.mainfx.broadcast_colors | Broadcast Colors | fx-native-broadcast-colors | 3 |
| plugins/cc_color_neutralizer | com.themikudev.mainfx.cc_color_neutralizer | CC Color Neutralizer | fx-native-cc-color-neutralizer | 17 |
| plugins/cc_color_offset | com.themikudev.mainfx.cc_color_offset | CC Color Offset | fx-native-cc-color-offset | 4 |
| plugins/cc_toner | com.themikudev.mainfx.cc_toner | CC Toner | fx-native-cc-toner | 7 |
| plugins/change_color | com.themikudev.mainfx.change_color | Change Color | fx-native-change-color | 9 |
| plugins/channel_mixer | com.themikudev.mainfx.channel_mixer | Channel Mixer | fx-native-channel-mixer | 13 |
| plugins/color_balance | com.themikudev.mainfx.color_balance | Color Balance | fx-native-color-balance | 10 |
| plugins/color_balance_hls | com.themikudev.mainfx.color_balance_hls | Color Balance (HLS) | fx-native-color-balance-hls | 3 |
| plugins/curves | com.themikudev.mainfx.curves | Curves | fx-native-curves | 4 |
| plugins/exposure | com.themikudev.mainfx.exposure | Exposure | fx-native-exposure | 13 |
| plugins/gamma_pedestal_gain | com.themikudev.mainfx.gamma_pedestal_gain | Gamma/Pedestal/Gain | fx-native-gamma-pedestal-gain | 13 |
| plugins/hue_saturation | com.themikudev.mainfx.hue_saturation | Hue/Saturation | fx-native-hue-saturation | 25 |
| plugins/leave_color | com.themikudev.mainfx.leave_color | Leave Color | fx-native-leave-color | 5 |
| plugins/levels | com.themikudev.mainfx.levels | Levels | fx-native-levels | 8 |
| plugins/levels_individual_controls | com.themikudev.mainfx.levels_individual_controls | Levels (Individual Controls) | fx-native-levels-individual-controls | 27 |
| plugins/photo_filter | com.themikudev.mainfx.photo_filter | Photo Filter | fx-native-photo-filter | 4 |
| plugins/tint | com.themikudev.mainfx.tint | Tint | fx-native-tint | 4 |
| plugins/tritone | com.themikudev.mainfx.tritone | Tritone | fx-native-tritone | 4 |
| plugins/vibrance | com.themikudev.mainfx.vibrance | Vibrance | fx-native-vibrance | 2 |
| plugins/video_limiter | com.themikudev.mainfx.video_limiter | Video Limiter | fx-native-video-limiter | 6 |

### Distort (17)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/bulge | com.themikudev.mainfx.bulge | Bulge | fx-native-bulge | 6 |
| plugins/cc_lens | com.themikudev.mainfx.cc_lens | CC Lens | fx-native-cc-lens | 3 |
| plugins/cc_power_pin | com.themikudev.mainfx.cc_power_pin | CC Power Pin | fx-native-cc-power-pin | 10 |
| plugins/cc_slant | com.themikudev.mainfx.cc_slant | CC Slant | fx-native-cc-slant | 6 |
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
| plugins/wave_warp | com.themikudev.mainfx.wave_warp | Wave Warp | fx-native-wave-warp | 8 |

### Generate (9)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/4_color_gradient | com.themikudev.mainfx.4_color_gradient | 4-Color Gradient | fx-native-4-color-gradient | 12 |
| plugins/beam | com.themikudev.mainfx.beam | Beam | fx-native-beam | 10 |
| plugins/cc_light_sweep | com.themikudev.mainfx.cc_light_sweep | CC Light Sweep | fx-native-cc-light-sweep | 9 |
| plugins/cell_pattern | com.themikudev.mainfx.cell_pattern | Cell Pattern | fx-native-cell-pattern | 16 |
| plugins/checkerboard | com.themikudev.mainfx.checkerboard | Checkerboard | fx-native-checkerboard | 9 |
| plugins/circle | com.themikudev.mainfx.circle | Circle | fx-native-circle | 8 |
| plugins/ellipse | com.themikudev.mainfx.ellipse | Ellipse | fx-native-ellipse | 9 |
| plugins/gradient_ramp | com.themikudev.mainfx.gradient_ramp | Gradient Ramp | fx-native-gradient-ramp | 7 |
| plugins/grid | com.themikudev.mainfx.grid | Grid | fx-native-grid | 11 |

### Keying (5)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/advanced_spill_suppressor | com.themikudev.mainfx.advanced_spill_suppressor | Advanced Spill Suppressor | fx-native-advanced-spill-suppressor | 3 |
| plugins/difference_matte | com.themikudev.mainfx.difference_matte | Difference Matte | fx-native-difference-matte | 5 |
| plugins/extract | com.themikudev.mainfx.extract | Extract | fx-native-extract | 5 |
| plugins/linear_color_key | com.themikudev.mainfx.linear_color_key | Linear Color Key | fx-native-linear-color-key | 6 |
| plugins/unmult | com.themikudev.mainfx.unmult | Unmult | fx-native-unmult | 6 |

### Matte (1)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/simple_choker | com.themikudev.mainfx.simple_choker | Simple Choker | fx-native-simple-choker | 2 |

### Noise & Grain (3)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/noise | com.themikudev.mainfx.noise | Noise | fx-native-noise | 3 |
| plugins/noise_alpha | com.themikudev.mainfx.noise_alpha | Noise Alpha | fx-native-noise-alpha | 8 |
| plugins/noise_hls | com.themikudev.mainfx.noise_hls | Noise HLS | fx-native-noise-hls | 6 |

### Obsolete (6)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/color_key | com.themikudev.mainfx.color_key | Color Key | fx-native-color-key | 4 |
| plugins/fast_blur | com.themikudev.mainfx.fast_blur | Fast Blur | fx-native-fast-blur | 3 |
| plugins/gaussian_blur_legacy | com.themikudev.mainfx.gaussian_blur_legacy | Gaussian Blur (Legacy) | fx-native-gaussian-blur-legacy | 3 |
| plugins/luma_key | com.themikudev.mainfx.luma_key | Luma Key | fx-native-luma-key | 5 |
| plugins/reduce_interlace_flicker | com.themikudev.mainfx.reduce_interlace_flicker | Reduce Interlace Flicker | fx-native-reduce-interlace-flicker | 1 |
| plugins/spill_suppressor | com.themikudev.mainfx.spill_suppressor | Spill Suppressor | fx-native-spill-suppressor | 4 |

### Perspective (1)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/drop_shadow | com.themikudev.mainfx.drop_shadow | Drop Shadow | fx-native-drop-shadow | 6 |

### Stylize (11)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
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
| plugins/threshold | com.themikudev.mainfx.threshold | Threshold | fx-native-threshold | 1 |

### Transition (11)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/block_dissolve | com.themikudev.mainfx.block_dissolve | Block Dissolve | fx-native-block-dissolve | 3 |
| plugins/cc_grid_wipe | com.themikudev.mainfx.cc_grid_wipe | CC Grid Wipe | fx-native-cc-grid-wipe | 7 |
| plugins/cc_image_wipe | com.themikudev.mainfx.cc_image_wipe | CC Image Wipe | fx-native-cc-image-wipe | 6 |
| plugins/cc_jaws | com.themikudev.mainfx.cc_jaws | CC Jaws | fx-native-cc-jaws | 7 |
| plugins/cc_light_wipe | com.themikudev.mainfx.cc_light_wipe | CC Light Wipe | fx-native-cc-light-wipe | 8 |
| plugins/cc_line_sweep | com.themikudev.mainfx.cc_line_sweep | CC Line Sweep | fx-native-cc-line-sweep | 5 |
| plugins/gradient_wipe | com.themikudev.mainfx.gradient_wipe | Gradient Wipe | fx-native-gradient-wipe | 6 |
| plugins/iris_wipe | com.themikudev.mainfx.iris_wipe | Iris Wipe | fx-native-iris-wipe | 5 |
| plugins/linear_wipe | com.themikudev.mainfx.linear_wipe | Linear Wipe | fx-native-linear-wipe | 3 |
| plugins/radial_wipe | com.themikudev.mainfx.radial_wipe | Radial Wipe | fx-native-radial-wipe | 5 |
| plugins/venetian_blinds | com.themikudev.mainfx.venetian_blinds | Venetian Blinds | fx-native-venetian-blinds | 3 |

### Utility (1)

| Directory | Plugin ID | After Effects counterpart | Catalog ID | Params |
| --- | --- | --- | --- | --- |
| plugins/cineon_converter | com.themikudev.mainfx.cineon_converter | Cineon Converter | fx-native-cineon-converter | 7 |

Two-input transitions (Linear Wipe, Radial Wipe, Iris Wipe, Block Dissolve, Venetian Blinds) declare a required image input named `to` (pass `--effect-input to=shot2.png`). Set Channels accepts optional image inputs red_source, green_source, blue_source, alpha_source. Every plugin has a README.md with exact semantics, formulas, alpha handling and documented limits, and a SKILL.md skill.

## Build

Requirements: SDK 1.5.1 (Build.exe from NinoCut-1.5.1-plugin-sdk.zip); optional NinoCut CLI 1.5.1 for local testing. The SDK builder is self-contained (no Rust toolchain or network needed).

~~~powershell
$sdk = "D:\path\to\NinoCut-1.5.1-plugin-sdk"
foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --check --json   # validate metadata, skills and DSL
  & "$sdk\Build.exe" --dir $d.FullName --json         # write plugins\<slug>\plugin.wasm
}

# Release assets named per suite manifest
New-Item -ItemType Directory -Force dist | Out-Null
foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --out "dist\$($d.Name).wasm" --json
}
~~~

The root suite manifest can be regenerated from the individual manifests with a small script (every nested manifest must equal plugins/<slug>/marketplace.json byte-for-byte semantically). The committed plugin.wasm files were produced by Build.exe 1.5.1 from the effect.ncut sources in this repository.

## Local render test

~~~powershell
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"
$cli = "D:\path\to\NinoCut-Portable.exe"
& $cli plugin install plugins\glow --version 1.5.1 --json
& $cli plugin enable com.themikudev.mainfx.glow --json
& $cli render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.glow --effect-preset soft_bloom `
  --session-id <ID> --json

# Keyframed animated parameter (example: Glow intensity 1 -> 2 over frames 0..30)
& $cli render start project.json --output out.png --frame 15 `
  --effect-plugin com.themikudev.mainfx.glow `
  --effect-params '{"glow_intensity":{"keyframes":[{"frame":0,"value":1.0},{"frame":30,"value":2.0}],"interpolation":"ease"}}' `
  --session-id <ID> --json

# Two-input transition
& $cli render start project.json --output wipe.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.linear_wipe --effect-preset quarter `
  --effect-input to=shot2.png --session-id <ID> --json
~~~

## Verification record (this build)

- SDK Build.exe 1.5.1 --check --json: **105/105 ok**, diagnostics empty.
- SDK Build.exe 1.5.1 build --json: **105/105 ok**.
- NinoCut CLI 1.5.1 local install: **105/105 installed, 105 enabled** (isolated NINOCUT_PLUGIN_ROOT).
- Preset renders: **444/444 ok**; default/first-preset smoke renders: **105/105 ok**.
- Keyframed parameter test: glow with glow_intensity keyframes (frame 0 = 1.0, frame 30 = 2.0, ease) rendered at frame 15 ok.
- Extra image input plumbing: two-input transitions and map-input effects rendered with --effect-input; Linear Wipe quarter preset shows the second image at pixel (1,1) and original source at center (32,32) and (62,32); missing required inputs fail with a typed error.
- Plugin skills: NinoCut CLI 1.5.1 --get-skills --dir skills-v151 --json succeeded and wrote SKILL.md files (bundled + plugin skills).
- Suite manifest: 105 entries, unique ids, assets <slug>.wasm, paths plugins/<slug>, nested manifests strictly equal to plugins/<slug>/marketplace.json; 105 release assets built with Build.exe --out match committed plugin.wasm SHA-256 hashes.
- Batch 2 integration: 50 additional deferred effects implemented in parallel batches and validated with Build.exe 1.5.1 check/build, CLI local install/enable, per-preset renders (295 new + 149 existing = 444/444) and smoke renders (105/105).
- NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call which scales with frame size; all 444 preset/default renders pass at 64x64, but maximum-cost multi-tap/iterative effects can exhaust fuel at higher resolutions (see SDK_GAPS_V3.md section 7).

## Host fuel budget note

NinoCut 1.5.1 enforces a 200M WASM fuel budget per process_v2 call; consumption scales with frame size. Heavy shaders were rewritten with fuel-bounded kernels (5-tap Gaussian passes, 2x2 Mosaic averaging, 16-direction key thinning, sample caps) and all presets pass at 64x64 test resolution, but maximum-cost presets and multi-tap effects can still exhaust fuel at 128x128 and above. This is a host/SDK constraint tracked in [SDK_GAPS_V3.md](SDK_GAPS_V3.md) section 7 (HOST-FUEL-BUDGET), not an effect-level missing feature.

## License

MIT. Original NinoCut DSL v3 implementations; After Effects names are referenced only for compatibility/porting documentation.
