---
name: video-editor
description: Assemble scene assets, narration, music and captions into a vertical MP4 using FFmpeg.
---
# Video Editor

## Inputs
Scene media, narration audio, optional licensed music, SRT captions and target duration.

## Procedure
1. Validate all input files and scene order.
2. Normalize/crop or pad visuals to 1080×1920 (9:16); preserve the subject.
3. Set scene durations to match narration and use restrained transitions.
4. Mix narration clearly above optional licensed background music.
5. Add subtitles with safe margins and legible contrast.
6. Export H.264 MP4 with AAC audio and a broadly compatible frame rate.
7. Re-open or probe the result and verify duration, dimensions, audio and subtitle sync.

Use FFmpeg when installed. Never claim an export exists unless the file was actually rendered and checked. Preserve intermediate files for revisions.
