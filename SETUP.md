# Setup

## Core tools
- **FFmpeg**: final assembly, scaling, audio mix and export.
- **Whisper**: speech transcription / subtitle timing and quality checks.
- **Piper TTS**: local text-to-speech when a compatible voice model is installed.
- An image or video generation provider: choose a genuinely free tier or local model; check current limits before relying on it.

## Install on a computer / hosted runner
Install FFmpeg and Python 3.10+. Install the required Python packages for the chosen Whisper and Piper implementations. Keep model weights and generated media out of Git unless they are small, licensed and intentionally versioned.

## Phone-first use
Use a mobile browser or GitHub mobile app to edit prompts and scripts. Heavy video rendering and local AI models generally need a computer or hosted compute; a phone-only workflow may use browser-based services and their free-tier limits. Do not assume a provider is free or unlimited.

## Suggested project output layout
```
output/<project-id>/
  script.md
  scenes.json
  prompts.txt
  narration.wav
  captions.srt
  thumbnail-notes.md
  final.mp4
  publish-pack.md
```

## Secrets
Store API keys only in environment variables or GitHub Actions Secrets. Never commit tokens, passwords, private keys or personal account data.
