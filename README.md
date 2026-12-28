# Telegram TinyASR Khmer webapp

A small local web UI for Telegram's `TelegramMessenger/TinyASR` Khmer speech-to-text pack.

- Runs in the browser with WebAssembly.
- Audio stays on this Mac.
- Uses `models/en-km.tzf.gz` from Hugging Face.
- Supports microphone recording and audio/video file transcription.

## Run

```bash
cd telegram-tinyasr-khmer-web
python3 -m http.server 8080
```

Open http://127.0.0.1:8080 and allow microphone access if recording. A local HTTP server is required for WebAssembly workers and model loading; opening `index.html` directly will not work reliably.

Source model: https://huggingface.co/TelegramMessenger/TinyASR
Runtime: https://github.com/dkaraush/tinyasr
