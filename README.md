# Clipper

Turn a long video into ready-to-post **Shorts, Reels and TikToks** on your own PC or Mac: it finds the best
moments, frames them vertically, adds word-by-word captions and evens out the sound.

**Free.** Everything runs on your PC; your videos are never uploaded.

## Download

Get the newest version from **[Releases](../../releases/latest)**:

| File | For |
|---|---|
| `Clipper-GPU-setup.exe` | PCs with an **NVIDIA** graphics card (much faster) |
| `Clipper-CPU-setup.exe` | Any Windows 10/11 PC (slower) |
| `Clipper-mac.dmg` | Macs with Apple Silicon (M1 or newer), macOS 12+ |

Everything is included: no extra downloads on first run.

### "Windows protected your PC"

Clipper isn't code-signed (it's a free personal project), so Windows shows this warning the first time.
Click **More info** → **Run anyway**. The installer only installs Clipper for your Windows user.

### Mac: "Apple could not verify Clipper"

Clipper isn't notarized by Apple (free personal project). Open the .dmg, drag Clipper to Applications, try to open
it once, then go to **System Settings → Privacy & Security** and click **Open Anyway** (enter your password).
After that it opens normally.

## What it does

- Drop a long video (MP4, MOV, MKV, WebM; any length, up to 4K and beyond).
- Picks the best moments: with the free picker, or with **AI** (Claude, ChatGPT, Gemini or Grok) if you add your own key.
- Frames them for 9:16, 4:5, 1:1 or 16:9: follows the speaker, split screen for two people, follows the action in
  gameplay and sports.
- Word-by-word captions (English) in 11 styles and 7 fonts.
- Short editor: trim, change layout or who to follow, fix caption words, rename.
- Export in 720p, 1080p, 1440p or 4K.

## AI (optional): Claude, ChatGPT, Gemini or Grok

Clipper works without AI. With **your own** API key from one of these AI companies, the AI picks the moments (with
titles) and checks caption words. In Clipper, click **AI: off** in the top bar, choose the company, paste your key
and press **Test and save** (the test is free).

| AI | Company | Get a key |
|---|---|---|
| Claude | Anthropic | [console.anthropic.com](https://console.anthropic.com) → API keys |
| ChatGPT | OpenAI | [platform.openai.com](https://platform.openai.com) → API keys |
| Gemini | Google | [aistudio.google.com](https://aistudio.google.com) → Get API key |
| Grok | xAI | [console.x.ai](https://console.x.ai) → API keys |

- **Several keys:** add more than one and set their order. If one fails (outage, no credit, a refusal), the next
  one is asked; if all fail, the free picker takes over.
- **Speed or Quality:** each AI's quick or strongest model; you can change the models under **Models**.
- Cost is billed by that company to your account: a few cents per video (Claude: about **$0.03** Speed to
  **$0.06** Quality). Tip: set a monthly spending limit in their console.
- Your keys are stored encrypted on your PC (Windows: for your user; Mac: in your Keychain), and each key is only
  sent to its own company.
- With a key, only the spoken words as text (and a few still frames for action videos) go to the AI company whose
  key is used.

## Error reports (optional)

If something fails, a **Send report** button can open your email app with a short report (what failed, app version,
your system, the video's length and format). File names, folder paths and keys are removed, and nothing is sent
unless you press Send. Clipper asks once at first start whether to offer this; change it any time in AI settings.

## Requirements

- Windows 10 or 11, 64-bit, ~5 GB free disk space; or a Mac with Apple Silicon and macOS 12 or newer.
- GPU edition: an NVIDIA graphics card with a recent driver. Other PCs: use the CPU edition.

## Licenses

Clipper uses open-source software, including FFmpeg (LGPL 2.1+), OpenAI Whisper, OpenCV and others. See
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), also available in Clipper under **AI settings → Licenses**.
