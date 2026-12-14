# GPU runtime: practical launch path

## What can run now without owning a GPU

### Option A — public Wan 2.2 S2V demo (recommended first test)
Open: https://wan2.video/wan2.2-s2v

Inputs: one character image + Bengali MP3/WAV/M4A.
Output: a talking/performance video with generated motion and lip movement.
The page says it calls the official Wan-AI Hugging Face Space and requires no personal GPU or API key. Public queues, pauses and usage limits apply. Do not upload private photos or sensitive audio.

Official upstream Space: https://huggingface.co/spaces/Wan-AI/Wan2.2-S2V

### Option B — public Wan 2.2 TI2V-5B Space
Official model/demo: https://huggingface.co/spaces/Wan-AI/Wan-2.2-5B
This is a public demo; availability and queue time are controlled by its operator.

## If self-hosting is required

- Official Wan 2.2 TI2V-5B inference lists a single GPU with at least 24 GB VRAM for 720p.
- The A14B text-to-video example lists at least 80 GB VRAM.
- Do not assume a free notebook has enough VRAM. Google Colab free GPU access is restricted and not guaranteed; Kaggle's free GPU availability and weekly quota can change.
- Never start paid GPU compute without the account owner's explicit approval.

Official model instructions: https://github.com/Wan-Video/Wan2.2

## Current limitation

ChatGPT's GitHub connection can commit code and configuration, but it cannot allocate a GPU, sign in to a user's Hugging Face/Kaggle/Colab account, or keep a remote GPU process running. A public demo is the only no-credential route to test immediately. A persistent private endpoint requires an external GPU host and owner-controlled account/billing.

## Test checklist

1. Create a simple cartoon character image (not a real person's private photo).
2. Generate or provide a short Bengali voice clip.
3. Open the public S2V demo and submit image + audio.
4. Wait for the public queue; download the returned MP4 if successful.
5. Check lip sync, Bengali audio, framing and visual consistency before using it.
