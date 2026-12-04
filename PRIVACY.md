# Clipper Privacy Notice

Clipper is built to keep your videos on your own computer. This page explains exactly what stays local and what doesn't.

## What stays on your PC

- **Your videos.** Clipper processes video files locally. Your video files are never uploaded by Clipper.
- **Your clips and edits.** Everything Clipper creates is saved on your computer.
- **Transcription.** Speech-to-text runs locally on your machine.
- **Free moment picker.** The free picker runs entirely on your PC and sends nothing over the internet.

## What is sent when you use the optional AI picker

Only when you add your own API key from an AI company (Anthropic Claude, OpenAI ChatGPT, Google Gemini or xAI Grok),
and only for the videos you process with AI, Clipper sends the following to that company:

- the **spoken words of the video as text** (the transcript);
- **a few still frames** for action videos.

Your video file itself is not sent. This data goes directly from your computer to the AI company whose key is used,
with your own API key. It does not pass through any server run by the author of Clipper. If you add keys from
several companies, the next one is used only when the one before it fails.

Each company handles this data under its own terms and privacy policy:

- Anthropic: https://www.anthropic.com/legal/privacy
- OpenAI: https://openai.com/policies/privacy-policy
- Google: https://policies.google.com/privacy
- xAI: https://x.ai/legal/privacy-policy

## Your API keys

- Your API keys are stored encrypted on your PC (Windows: for your user account; Mac: in your Keychain).
- Each key is sent only to the company it belongs to, to make the requests described above.
- You can remove them at any time in Clipper's AI settings.

## Error reports (optional)

When Clipper first starts, it asks whether it may prepare error reports. If you allow it and something fails, a
**Send report** button opens your own email app with a short report addressed to clipmax.support@gmail.com: what
failed and at which step, the app version, your operating system, the video's length, size and format, and which AI
company (if any) was in use. It never contains your videos, the words spoken in them, file names, folder paths or API
keys. Nothing is sent unless you press Send in your email app, and you can read or change the report first. Reports
are used only to fix problems in Clipper. You can turn this off any time in AI settings.

## What the author receives

The author of Clipper does not receive your videos, transcripts, frames, clips or API keys. The only thing the author
can receive is an error report that you choose to send yourself.

## Questions

Open an issue at https://github.com/prmoon1/clipper-downloads/issues
