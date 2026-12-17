# NinoCut-MainFX

Official NinoCut effect suite monorepo. Each effect is an independent, sandboxed
WebAssembly effect project built with the **NinoCut plugin SDK 1.3.0** from the
After Effects effect ecosystem.

> **Working rule for this suite:** implement an After Effects effect only when
> every required control and algorithm can be expressed with the current SDK.
> If a missing SDK feature blocks an effect, record the gap in
> [SDK_GAPS.md](SDK_GAPS.md) and skip that effect for now.

## Current status (2026-12-17)

| Metric | Count |
| --- | ---: |
| Catalog effects tracked in [inventory/effects.json](inventory/effects.json) | 1161 |
| Implemented and validated | 5 |
| Audited and skipped (missing SDK features) | 298 (all native After Effects effects except the 5 implemented) |
| Third-party catalog effects pending audit | 858 |
| NinoCut SDK | 1.3.0 (NinoCut v1.3.0 release) |
| Smoke-tested with | NinoCut CLI 1.3.0 (portable) |

See [SUITE_STATUS.md](SUITE_STATUS.md) for the full status tables and
[SDK_GAPS.md](SDK_GAPS.md) for the missing SDK features that block the
remaining After Effects effects.

## Layout

~~~text
effects/
  brightness_contrast/   marketplace.json  README.md  effect.ncut  plugin.wasm
  posterize/             marketplace.json  README.md  effect.ncut  plugin.wasm
  threshold/             marketplace.json  README.md  effect.ncut  plugin.wasm
  sharpen/               marketplace.json  README.md  effect.ncut  plugin.wasm
  vibrance/              marketplace.json  README.md  effect.ncut  plugin.wasm
inventory/
  effects.json           machine-readable status of all 1161 catalog effects
SDK_GAPS.md              missing SDK features (with evidence and blocked effects)
SUITE_STATUS.md          implemented / skipped / pending tables and workflow
LICENSE                  MIT
~~~

### Why there is no root marketplace.json

NinoCut v1.3.0 plugins are strictly **one plugin repository = one effect**, with
marketplace.json, README.md and effect.ncut required at the repository root and
a fixed plugin.wasm release asset. NinoCut-MainFX is a multi-effect suite; the
suite layout was chosen so every effect is a complete, independently buildable
SDK plugin project under effects/<dir>/. A root marketplace.json would have to
declare a single effect and would misrepresent the repository. Multi-effect
suite support is recorded as gap GAP-SUITE in [SDK_GAPS.md](SDK_GAPS.md).

Each effects/<dir>/ folder is a valid local plugin directory: after building,
install it locally with ninocut plugin install effects/<dir> --version 1.0.0.
Marketplace installation of the whole suite is not available until NinoCut adds
suite support or each effect is published from its own single-effect repo.

## Implemented effects

| Directory | Plugin ID | After Effects counterpart | Category | Parameters |
| --- | --- | --- | --- | --- |
| effects/brightness_contrast | com.themikudev.mainfx.brightness_contrast | Brightness & Contrast | Color Correction | brightness (-1..1, 0), contrast (0..2, 1) |
| effects/posterize | com.themikudev.mainfx.posterize | Posterize | Stylize | level (2..255, 32) |
| effects/threshold | com.themikudev.mainfx.threshold | Threshold | Stylize | level (0..255, 127) |
| effects/sharpen | com.themikudev.mainfx.sharpen | Sharpen | Blur & Sharpen | amount (0..2, 0.5) |
| effects/vibrance | com.themikudev.mainfx.vibrance | Vibrance | Color Correction | vibrance (-100..100, 0), saturation (-100..100, 0) |

All five are documented with exact semantics, After Effects reference, alpha
handling and known differences in their individual README files. All RGB math
runs on unpremultiplied color and re-premultiplies by the unchanged alpha so
transparent edges stay correct.

## Build

Requirements: the NinoCut v1.3.0 plugin SDK (Build.exe from
NinoCut-1.3.0-plugin-sdk.zip) and optional NinoCut CLI 1.3.0 for local testing.
The SDK builder is self-contained (no Rust toolchain or network needed).

~~~powershell
# Validate metadata, README and compile the DSL without writing output
.\Build.exe --dir effects\brightness_contrast --check --json
.\Build.exe --dir effects\posterize --check --json
.\Build.exe --dir effects\threshold --check --json
.\Build.exe --dir effects\sharpen --check --json
.\Build.exe --dir effects\vibrance --check --json

# Build plugin.wasm next to effect.ncut
.\Build.exe --dir effects\brightness_contrast --json
.\Build.exe --dir effects\posterize --json
.\Build.exe --dir effects\threshold --json
.\Build.exe --dir effects\sharpen --json
.\Build.exe --dir effects\vibrance --json
~~~

The committed plugin.wasm files were produced by the SDK 1.3.0 builder from the
effect.ncut sources in this repository. Rebuild after editing any source or
parameter default.

## Local install and render test

~~~powershell
$env:NINOCUT_PLUGIN_ROOT = "D:\path\to\isolated-plugin-root"
ninocut plugin install effects\brightness_contrast --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.brightness_contrast --json
ninocut render start project.json --output out.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.brightness_contrast ^
  --effect-params '{"brightness":0.1,"contrast":1.2}' ^
  --session-id <ID> --json
~~~

## Verification record (this build)

- SDK Build.exe 1.3.0 --check --json: **ok: true** for all 5 effects
  (statements/locals/params: brightness_contrast 12/9/2, posterize 12/9/1,
  threshold 10/7/1, sharpen 31/28/1, vibrance 21/18/2).
- SDK Build.exe 1.3.0 build --json: **ok: true**; plugin.wasm sizes 1735–2602
  bytes.
- NinoCut CLI 1.3.0 local smoke test (isolated NINOCUT_PLUGIN_ROOT; 64×64
  project with background #4080C0): install, enable, and render with
  --effect-plugin succeeded for all 5 effects.
- Center-pixel checks: base (64,128,192); Brightness & Contrast
  (brightness 0.1, contrast 1.2) → (77,154,230); Posterize (level 2) →
  (0,255,255); Threshold (level 100) → white (255,255,255); Sharpen (amount
  0.5) → unchanged (64,128,192) on flat color; Vibrance (vibrance 100,
  saturation 0) → (37,132,228). These match the documented formulas.

## Relationship to the After Effects catalog

The effects are selected and tracked from the local research catalog
AFTER_EFFECTS_EFFECT_CATALOG.md (After Effects 27.0.1, 2026-12-17, 1161
entries). Each inventory entry keeps the catalog anchor (source_anchor) for
traceability. After Effects and third-party product names are referenced only
for identification and compatibility; this suite is not affiliated with or
endorsed by Adobe, Boris FX, Maxon or any other vendor.

SDK version investigated: NinoCut v1.3.0 plugin SDK (README.md, TUTORIAL.md,
template/ and skills/plugin-usage in NinoCut-1.3.0-plugin-sdk.zip and
NinoCut-1.3.0-skills.zip) plus read-only NinoCut docs. The NinoCut repository
was not modified.

## License

MIT — see [LICENSE](LICENSE). No third-party assets or code are bundled; all
effect sources are original NinoCut DSL implementations.
