# Universal Radhe — Google Colab Batch Reels Renderer

Free-tier Google Colab CPU notebook that renders 1080×1920 vertical Reels with:
- **Headless Chromium (Playwright)** + **HarfBuzz** + **Noto Sans Devanagari / Gujarati / Color Emoji** (clean Hindi, Gujarati, English, `₹`, and emoji shaping)
- **`edge-tts`** neural voiceover (`hi-IN`, `gu-IN`, `en-IN`)
- **`ffmpeg`** smooth slide-up crossfades (H.264 / AAC)
- Saves MP4s, `captions.txt`, `batch_manifest.json` (with SHA-256 hashes), and a single `.zip` to Google Drive or `/content/`

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YoginManiya/universal-radhe-reels/blob/main/Universal_Radhe_Colab_Batch_Renderer.ipynb)

*Contains zero secrets, credentials, or personal data. Run manually via **Runtime → Run all** (no anti-idle scripts).*
