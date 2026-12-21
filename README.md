# NinoCut-MainFX

Official effect suite for **NinoCut** — clean-room After Effects and third-party effect plugins built for the NinoCut plugin SDK (`ninocut.plugin/v3`).

## Overview

- **Plugin sources:** `plugins/<slug>/` contains `marketplace.json`, `effect.ncut`, `README.md` and `SKILL.md` for each implemented plugin. Built `*.wasm` payloads are **not** committed here; they live in the GitHub Releases.
- **Suite manifest:** root `marketplace.json` (`ninocut.plugin-suite/v1`) lists **all 780** implemented plugins. The former 256-entry cap was removed in NinoCut 1.10.0 and the suite JSON schema was updated in NinoCut 1.11.0, so no plugins are beyond cap anymore. The uncapped 780-plugin suite manifest requires **NinoCut 1.11.0 or newer** (v1.10.0 was already uncapped at runtime but its bundled schema still had `maxItems: 256` and its marketplace release-list API response limit broke official installs of large suites, fixed in 1.11.0).
- **Coverage:** 780 implemented plugins (229 native After Effects clean-room ports + 551 third-party clean-room remakes; all 780 suite-listed).
- **Canonical coverage (v3.0.0):** **780 suite-listed plugins / 780 implemented**. Remaining catalog entries (1,161 total): **381 skipped** with documented real SDK/host gaps — 74 native After Effects effects (NinoCut issue #11/#20) and 307 third-party effects. **Eligible clean-room backlog: 0**; all 780 implemented plugins are listed in the official suite manifest.
- **SDK / CLI:** built and validated with **NinoCut 1.11.0** / plugin SDK **1.11.0**.

## Setup

Requirements: [NinoCut v1.11.0](https://github.com/theMikudev/NinoCut/releases/tag/v1.11.0) and the matching `NinoCut-1.11.0-plugin-sdk.zip` (minimum v1.11.0 for the uncapped 780-plugin suite manifest).

```powershell
# Build all plugin sources into dist/<slug>.wasm (outside the repo tree)
$sdk = "D:\path\to\NinoCut-1.11.0-plugin-sdk"
$cli = "D:\path\to\NinoCut-Portable.exe"
New-Item -ItemType Directory -Force dist | Out-Null
foreach ($d in Get-ChildItem plugins -Directory) {
  & "$sdk\Build.exe" --dir $d.FullName --check --json
  & "$sdk\Build.exe" --dir $d.FullName --out "dist\$($d.Name).wasm" --json
}
```

```powershell
# Install the official suite from the latest GitHub Release
& $cli plugin install-official --json

# Or install any plugin locally from source
& $cli plugin install plugins\glow --version 1.11.0 --json
& $cli plugin enable com.themikudev.mainfx.glow --json

# Render with the plugin
& $cli render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.glow --effect-preset soft_bloom `
  --session-id <ID> --json
```

## Links

- Releases / WASM assets: https://github.com/theMikudev/NinoCut-MainFX/releases
- Issues & templates: https://github.com/theMikudev/NinoCut-MainFX/issues
- NinoCut main repository: https://github.com/theMikudev/NinoCut
- Upstream SDK gaps (issue #11): https://github.com/theMikudev/NinoCut/issues/11

License: MIT — see [LICENSE](LICENSE).
