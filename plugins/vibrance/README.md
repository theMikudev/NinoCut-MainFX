# Vibrance

NinoCut MainFX effect `com.themikudev.mainfx.vibrance`.

Adjusts color intensity with two controls: `vibrance` applies a chroma-weighted
boost that affects low-chroma colors more than already saturated colors, and
`saturation` applies a global saturation scale around Rec.709 luminance. Color
math runs on unpremultiplied RGB; alpha is preserved.

## After Effects reference

- Source catalog: **After Effects 27.0.1 → Color Correction → Vibrance**
  (native Adobe effect; catalog ID `fx-native-vibrance`).
- Adobe's catalogue entry lists `Vibrance` and `Saturation` as the effect's
  controls; the page does not publish Adobe's exact math. NinoCut's formula is an
  original, documented implementation with the same control intent:
  - `chroma = max(R,G,B) - min(R,G,B)`
  - `vfactor = 1 + (vibrance / 100) * (1 - chroma)`
  - `sfactor = 1 + saturation / 100` (applied around luma after vibrance)
- It is therefore not claimed to be bit-identical to After Effects.

## Parameters

| Name | Type | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- |
| `vibrance` | float | `0.0` | `-100.0` | `100.0` | Chroma-weighted vibrance; low-chroma colors change most, fully saturated colors are least affected. |
| `saturation` | float | `0.0` | `-100.0` | `100.0` | Global saturation around luminance; -100 = grayscale, +100 = 2× chroma. |

## Behavior

- **RGB:** Rec.709 luminance weights `0.2126/0.7152/0.0722`; vibrance first, then
  saturation; output clamped to 0–1.
- **Alpha:** unchanged; unpremultiply → adjust → re-premultiply.
- **Edges:** none; pure per-pixel operation.
- **Determinism:** per-pixel, no randomness/clock/external state.

## Build and test

```powershell
.\Build.exe --dir effects\vibrance --check --json
.\Build.exe --dir effects\vibrance --json
ninocut plugin install effects\vibrance --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.vibrance --json
```

Built with NinoCut plugin SDK 1.3.0.

## License

MIT. Original NinoCut effect source; no third-party assets are bundled.
