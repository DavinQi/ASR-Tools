# ASR-Tools

> A one-stop debugging toolkit for speech recognition and AI conversation, built with pure frontend technologies (HTML/CSS/JS). No backend server is required to run. It supports real-time WS speech-to-text subtitles, recording to MP3, streaming AI sessions, and more.

## Live Demo

Open `docs/index.html` directly in your browser for the toolkit navigation page, or open individual tool pages separately.

```bash
# Option 1: Open directly in the browser
open docs/index.html

# Option 2: Start a local static server (recommended to avoid CORS issues)
cd docs && python3 -m http.server 8080
# Then visit http://localhost:8080
```

## Feature Overview

| Tool | File | Core Capabilities |
|------|------|-------------------|
| Real-Time Speech Recognition | `lod-media.html` | Capture system audio and stream it to a Fun-ASR service via WebSocket, displaying recognition results instantly |
| AI Agent Chat | `chat-aliAgent-Stream.html` | Streaming conversation with Alibaba Cloud Bailian intelligent assistant, featuring thinking process display, session management, and a typewriter effect |
| Multi-Format Audio Streaming | `lod-webm-many.html` | Upload audio files (WebM, MP3, WAV, OGG, M4A, FLAC, AAC, etc.), simulate dual-channel independent configuration and real-time recognition |
| Local Docker Test | `local-docker.html` | Connectivity and functional verification for containerized ASR services deployed locally via Docker |
| Local Recording & Download | `system-audio-to-mp3.html` | Record system or microphone audio and export it as an MP3 file for data testing and sample archiving |

## Quick Start

## Preview Address
https://davinqi.github.io/ASR-Tools


![image.png](https://img.cdn.apipost.cn/client/user/1391646/avatar/78805a221a988e79ef3f42d7c5bfd4186a0ffdc94797d.png "image.png")
 
1. **Clone the repository**
   ```bash
   git clone https://github.com/DavinQi/ASR-Tools
   cd ASR-Tools
   ```

2. **Launch the tools**
   - To use the AI chat or local recording features only, simply open the corresponding HTML file in your browser.
   - To test real-time speech recognition, please deploy a backend ASR service first (default connection is `ws://localhost:8080/ws/asr`), then open `lod-media.html` or `local-docker.html`.

3. **Configure the backend URL**
   - Each tool page usually contains an editable service address input field. Modify the WebSocket / HTTP endpoint according to your actual deployment environment.

## Project Structure

```
ASR-Tools/
├── README.md                          # Project documentation (Chinese)
├── README.en.md                       # Project documentation (English)
└── docs/                              # Toolkit directory
    ├── index.html                     # Toolkit navigation homepage
    ├── lod-media.html                 # Real-time speech recognition
    ├── chat-aliAgent-Stream.html      # AI Agent streaming chat
    ├── lod-webm-many.html             # Multi-format audio streaming
    ├── local-docker.html              # Local Docker testing
    └── system-audio-to-mp3.html       # Local recording & download
```

## Browser Support

- Latest stable versions of Chrome / Edge / Firefox
- Requires support for Web Audio API, WebSocket, and MediaDevices.getUserMedia
- HTTPS or `localhost` environment is recommended to ensure proper permission requests for microphone/system audio capture

## Notes

- Some features (such as system audio capture) depend on browser permissions. Please allow the relevant permission requests when using them for the first time.
- The real-time speech recognition tool connects to a local ASR service by default. Please ensure the service is running, or modify the connection address in the page.
- Each tool is an independent single-page application and can be copied directly to a target environment for use.

## License

[MIT](LICENSE)
