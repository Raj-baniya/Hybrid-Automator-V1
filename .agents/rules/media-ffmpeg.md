---
trigger: glob
globs: "app/packs/media_*/**/*.py"
---

# Media, Image Matting & FFmpeg Rendering Rules (`app/packs/media_*/`)

1. **Path-Only FFmpeg Escaping:** Always sanitize Windows file paths via `escape_ffmpeg_path(path)` before interpolating into FFmpeg filter arguments. Never globally replace `:` across an entire filtergraph expression.
2. **Mandatory Stream Normalization Before `xfade`:** Normalize every input clip (`scale`, `pad`, `setsar=1`, constant `fps=30`, `format=yuv420p`, `settb=AVTB`) before applying `xfade=transition=dissolve`.
3. **Audio Crossfade & Caption Offset Sync:** Pair every video `xfade` with an equal-duration `acrossfade` audio filter (`aresample=async=1`), and calculate transition offsets as `sum(prior_durations) - (index * dissolve_duration)` so `.ass` subtitles stay synchronized.
4. **GPU Cascade & Battery Guard:** Detect hardware encoders in order (`h264_nvenc` -> `h264_qsv` -> `h264_amf` -> `libx264` fallback). Defer heavy local renders to `catchup_queue` when battery < 25%.
5. **Pre-Cached `rembg` ONNX Weights & Edge Feathering:** Pre-download and SHA-256 verify `rembg` ONNX weights during `uv` pack installation before locking runtime egress, and apply `Pillow` alpha-matting feathering to eliminate edge halos.
