# Cartoon Studio (separate from Open Jarvis)

This folder tracks the independent Cartoon Zoon BD video workflow. It does not change the Android agent.

## Current setup

### Bengali voice
- Audify: https://github.com/pangasb/Audify
- Engine: Meta MMS Bengali TTS (facebook/mms-tts-ben), running in the browser through Transformers.js / ONNX.
- Expected output: Bengali speech audio. Voice quality and pronunciation must be listened to and checked before using it in a final video.
- Note: the upstream project currently describes its Live demo URL as a placeholder; use the source repository and do not assume a hosted demo is live.

### AI video
- Wan 2.2 official model: https://github.com/Wan-Video/Wan2.2
- Browser-based public demo directory: https://wan2.video/
- Wan 2.2 public GPU demos are shared and may queue, rate-limit, or stop working. They are not a guaranteed private API.
- For image-to-video experiments, NiftyVid is another open-source front end: https://github.com/IgorCSIS/nifty-vid
  - It depends on a public Hugging Face Space and has a short clip limit (about 4.5 seconds); availability is not guaranteed.

## Target production workflow

1. Write a new short Bengali story with entirely new character names.
2. Generate Bengali voice first and review pronunciation.
3. Create a character reference image and scene keyframes.
4. Animate each keyframe with a public Wan demo where available.
5. Assemble clips, voice, and exact-matching subtitles into a 9:16 MP4.
6. Review the rendered MP4 before calling it complete.

## Important constraints

- This repository documentation does not install model weights or provide GPU compute.
- Do not store Hugging Face, Cloudflare, or other API tokens in source files. Use repository secrets only if a later workflow actually needs them.
- Never claim a video or voice file exists until the file has been generated and checked.
- Shared public demos are experimental; free quotas and uptime can change.
