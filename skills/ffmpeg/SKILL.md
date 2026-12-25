---
name: ffmpeg
description: Use FFmpeg for reliable media inspection, scaling, audio mixing, subtitles and MP4 rendering.
---
# FFmpeg

- Check availability with `ffmpeg -version` and inspect inputs with `ffprobe`.
- Build reproducible commands; quote paths and handle spaces safely.
- Target vertical 1080×1920 output, H.264 video and AAC audio unless the target platform requires otherwise.
- Use scale-and-crop or scale-and-pad intentionally; do not distort aspect ratio.
- Burn subtitles only from a reviewed SRT/ASS file and keep captions inside safe margins.
- Verify output dimensions, duration, codecs and audio stream with ffprobe.
- Do not overwrite source media. If FFmpeg is missing, explain the dependency and provide a command recipe.
