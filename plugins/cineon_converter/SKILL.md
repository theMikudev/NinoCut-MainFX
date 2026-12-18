---
name: mainfx-cineon-converter
description: mainfx-cineon-converter usage notes for the NinoCut MainFX suite.
---

# Cineon Converter

Use `com.themikudev.mainfx.cineon_converter` for Cineon log/linear transfers. `conversion_type` is Log To Linear, Linear To Log or Log To Log; 10-bit black/white points (default 95/685 code values) define the log range and internal black/white points (default 0..1) the layer range; `gamma` > 1 lightens midtones; `highlight_rolloff` (0 = off, up to 10) adds a soft shoulder compressing only the brightest values. Alpha is preserved. Presets: log_to_linear, linear_to_log, log_to_log, soft_rolloff, lifted_midtones, custom_points.
