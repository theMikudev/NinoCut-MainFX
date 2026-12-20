# NinoCut-MainFX

Official effect suite for **NinoCut** — clean-room After Effects and third-party effect plugins built for the NinoCut plugin SDK (`ninocut.plugin/v3`).

## Overview

- **Plugin sources:** `plugins/<slug>/` contains `marketplace.json`, `effect.ncut`, `README.md` and `SKILL.md` for each implemented plugin. Built `*.wasm` payloads are **not** committed here; they live in the GitHub Releases.
- **Suite manifest:** root `marketplace.json` (`ninocut.plugin-suite/v1`) lists the **256** plugins allowed by the current SDK cap (`plugins.maxItems = 256`). Additional implemented plugins beyond that cap live under `plugins/<slug>/` and can be installed locally.
- **Coverage:** 780 implemented plugins (229 native After Effects clean-room ports + 551 third-party clean-room remakes; 256 suite-listed + 524 beyond cap).
- **Canonical coverage (v2.0.0):** **256 suite-listed plugins / 780 implemented**. Remaining catalog entries (1,161 total): **381 skipped** with documented real SDK/host gaps — 74 native After Effects effects (NinoCut issue #11/#20) and 307 third-party effects. **Eligible clean-room backlog: 0**; official suite listing beyond 256 is blocked by the manifest cap, while all 524 beyond-cap plugins are installable from `plugins/<slug>/`.
- **SDK / CLI:** built and validated with **NinoCut 1.8.0** / plugin SDK **1.8.0**.

## Setup

Requirements: [NinoCut v1.8.0](https://github.com/theMikudev/NinoCut/releases/tag/v1.8.0) and the matching `NinoCut-1.8.0-plugin-sdk.zip`.

```powershell
# Build all plugin sources into dist/<slug>.wasm (outside the repo tree)
$sdk = "D:\path\to\NinoCut-1.8.0-plugin-sdk"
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

# Or install any plugin locally from source (including beyond-cap plugins)
& $cli plugin install plugins\glow --version 1.8.0 --json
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
