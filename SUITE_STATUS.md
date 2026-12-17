# NinoCut-MainFX — Suite Status

Status of the After Effects effect porting effort tracked in [inventory/effects.json](inventory/effects.json). Research date: 2026-12-17. SDK: NinoCut plugin SDK 1.3.0.

## Status legend

| Status | Meaning |
| --- | --- |
| implemented | Effect project exists under effects/<id>/, passes SDK check/build, and was smoke-tested with NinoCut CLI 1.3.0. |
| skipped | Audited against the SDK; at least one required SDK feature is missing. Missing features are recorded in gaps[] and in SDK_GAPS.md. Skipped for now per project rule. |
| pending | Not yet audited; no claim has been made about feasibility. Third-party effects are all pending in this pass. |

## Totals

| Status | Count |
| --- | ---: |
| implemented | 5 |
| skipped (missing SDK feature) | 298 |
| pending audit | 858 |
| **total catalog effects** | **1161** |

Native After Effects 27.0.1 effects are fully triaged: **303** total = 5 implemented + 298 skipped. All third-party catalog effects remain pending audit.

## Implemented effects

| Directory | Plugin ID | After Effects effect | Category | Parameters (default, min..max) |
| --- | --- | --- | --- | --- |
| effects/brightness_contrast | com.themikudev.mainfx.brightness_contrast | Brightness & Contrast | Color Correction | brightness (default 0, -1..1); contrast (default 1, 0..2) |
| effects/posterize | com.themikudev.mainfx.posterize | Posterize | Stylize | level (default 32, 2..255) |
| effects/sharpen | com.themikudev.mainfx.sharpen | Sharpen | Blur & Sharpen | amount (default 0.5, 0..2) |
| effects/threshold | com.themikudev.mainfx.threshold | Threshold | Stylize | level (default 127, 0..255) |
| effects/vibrance | com.themikudev.mainfx.vibrance | Vibrance | Color Correction | vibrance (default 0, -100..100); saturation (default 0, -100..100) |

Every implemented effect has its own README.md with behavior, After Effects reference, alpha handling and limits; all were checked with Build.exe --check --json and built to plugin.wasm with SDK 1.3.0, then smoke-tested via NinoCut CLI 1.3.0 local install + render.

## Native After Effects audit by category

| Adobe category | Total | Implemented | Skipped (missing SDK feature) | Pending |
| --- | ---: | ---: | ---: | ---: |
| Perspective | 10 | 0 | 10 | 0 |
| 3D Channel | 8 | 0 | 8 | 0 |
| Expression Controls | 8 | 0 | 8 | 0 |
| Generate | 26 | 0 | 26 | 0 |
| Noise & Grain | 13 | 0 | 13 | 0 |
| Keying | 11 | 0 | 11 | 0 |
| Utility | 7 | 0 | 7 | 0 |
| Channel | 13 | 0 | 13 | 0 |
| Color Correction | 40 | 2 | 38 | 0 |
| Audio | 14 | 0 | 14 | 0 |
| Obsolete | 10 | 0 | 10 | 0 |
| Distort | 37 | 0 | 37 | 0 |
| Blur & Sharpen | 16 | 1 | 15 | 0 |
| Transition | 17 | 0 | 17 | 0 |
| Stylize | 26 | 2 | 24 | 0 |
| Simulation | 18 | 0 | 18 | 0 |
| Time | 8 | 0 | 8 | 0 |
| CINEMA 4D | 1 | 0 | 1 | 0 |
| Matte | 5 | 0 | 5 | 0 |
| Boris FX Mocha | 1 | 0 | 1 | 0 |
| Text | 2 | 0 | 2 | 0 |
| Immersive Video | 12 | 0 | 12 | 0 |

The 298 skipped native effects are grouped by gap in SDK_GAPS.md §5 and individually listed with gaps[] in inventory/effects.json. Effects skipped only because a feature is missing stay skipped until the SDK changes; no partial or approximated ports were added for them.

## Third-party backlog (pending audit)

| Vendor / product context | Effects | Status |
| --- | ---: | --- |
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
| **Total third-party pending** | **858** | pending audit |

## How to work the backlog

1. Pick the next pending effect from inventory/effects.json (prefer pointwise scalar-float effects first; they have the highest chance of fitting the current DSL).
2. Read its catalog entry/source docs and compare every required control and algorithm step against the current SDK capabilities (SKILL/TUTORIAL).
3. If any required feature is missing (see SDK_GAPS.md codes): change the inventory entry to "skipped", add gaps[] and a short note, add/extend the gap in SDK_GAPS.md, and stop work on that effect.
4. If all required features exist: create effects/<dir>/ with marketplace.json (id com.themikudev.mainfx.<name>), README.md, effect.ncut; run Build.exe --check --json and build --json; local-install and render-smoke-test with NinoCut CLI using an isolated NINOCUT_PLUGIN_ROOT; record the result, set status "implemented" with plugin_id and path.
5. Update this file via the inventory generator and keep README/SUITE_STATUS/SDK_GAPS consistent.
