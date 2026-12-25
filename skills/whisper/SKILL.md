---
name: whisper
description: Transcribe narration with Whisper and produce reviewed subtitle timing.
---
# Whisper

- Use an installed OpenAI Whisper-compatible implementation and identify the actual model/runtime.
- Select language explicitly when known; otherwise detect and verify.
- Transcribe the final narration track, not an unrelated preview.
- Review names, punctuation, numbers and hallucinated text in silent sections.
- Export SRT/VTT and retain the transcript for edits.
- Note model size, runtime requirements and whether inference is local or hosted. Never imply a hosted API is free.
