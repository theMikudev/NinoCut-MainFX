# Brightness & Contrast

NinoCut MainFX effect `com.themikudev.mainfx.brightness_contrast`.

Applies a contrast adjustment around mid-gray (`0.5`) followed by an additive
brightness offset in normalized RGB. Color math is done on unpremultiplied
(straight) RGB and re-premultiplied by the unchanged alpha, so transparent edges
do not pick up additive fringes.

## After Effects reference

- Source catalog: **After Effects 27.0.1 → Color Correction → Brightness & Contrast**
  (native Adobe effect; catalog ID `fx-native-brightness-contrast`).
- Adobe's Effect list flags the effect for GPU acceleration, Multi-Frame Rendering
  and 8/16/32-bpc color. This NinoCut implementation works on RGBA8 input, as
  required by the `ninocut.effect/v1` ABI.
- This is a control-compatible NinoCut implementation with normalized controls, not
  a byte-for-byte clone of After Effects' legacy 0–100 UI scaling.

## Parameters

| Name | Type | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- |
| `brightness` | float | `0.0` | `-1.0` | `1.0` | Additive brightness offset in normalized RGB units, applied after contrast. |
| `contrast` | float | `1.0` | `0.0` | `2.0` | Contrast multiplier around mid-gray 0.5 (1.0 unchanged, 0.0 collapses to gray). |

## Behavior

- **RGB:** `out = clamp((straight - 0.5) * contrast + 0.5 + brightness, 0, 1)`.
- **Alpha:** preserved unchanged; RGB is unpremultiplied before the operation and
  re-premultiplied after it.
- **Color space:** no color-space conversion is performed (same as the SDK ABI).
- **Determinism:** per-pixel, no randomness, clock, or external state.

## Build and test

```powershell
.\Build.exe --dir effects\brightness_contrast --check --json
.\Build.exe --dir effects\brightness_contrast --json
ninocut plugin install effects\brightness_contrast --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.brightness_contrast --json
```

Built with NinoCut plugin SDK 1.3.0; `plugin.wasm` is the compiled artifact from
`effect.ncut`.

## License

MIT. Original NinoCut effect source; no third-party assets are bundled.
