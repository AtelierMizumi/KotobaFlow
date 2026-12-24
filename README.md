# KotobaFlow 言葉フロー

Learn Japanese from videos you want to watch. Paste a YouTube link or upload a file, and KotobaFlow transcribes it, splits it into words, and lets you look each one up as the subtitles play. Everything runs on your own computer.

- **Subtitles that follow the voice,** with a transcript beside the video
- **Click a word** to see its dictionary form and meaning (JMDict)
- **A library** of the videos you have already processed
- **Works without a GPU.** An NVIDIA card makes transcription faster

## Quick start

You need Docker with Compose. The first start downloads a speech model, so it takes a while.

```bash
git clone https://github.com/AtelierMizumi/KotobaFlow.git
cd KotobaFlow
cp .env.example .env
./scripts/setup.sh              # dictionary and data files, once
docker compose up -d --build
```

Open <http://localhost:3000>.

With an NVIDIA GPU and `nvidia-container-toolkit`:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

## How it fits together

```text
┌────────────────────────────────────────────────────────┐
│                      Client/Browser                    │
│ ┌─────────────────┐ ┌────────────────────────────────┐ │
│ │  web-frontend   │ │      Client-side Engine        │ │
│ │  (Next.js)      │ │ - JMDict IndexedDB             │ │
│ │  Port: 3000     │ │ - Rule-based De-inflection     │ │
│ └────────┬────────┘ └────────────────────────────────┘ │
└──────────│─────────────────────────────────────────────┘
           │
           ▼
┌────────────────────────────────────────────────────────┐
│  api-gateway (NGINX Reverse Proxy - Port: 8000)        │
└────┬────────────────────────┬─────────────────────┬────┘
     │                        │                     │
     ▼                        ▼                     ▼
┌──────────────────┐  ┌────────────────┐  ┌──────────────────┐
│ inference-worker │  │ nlp-processor  │  │  media-handler   │
│ (Faster-Whisper) │  │ (SudachiPy)    │  │  (yt-dlp+FFmpeg) │
│ Port: 8001       │  │ Port: 8002     │  │  Port: 8003      │
└──────────────────┘  └───────┬────────┘  └──────────────────┘
                              │
                      ┌───────┴────────┐
                      │  jmdict.db     │
                      │  (SQLite)      │
                      └────────────────┘
```

## Services

| Service | Port | Description |
|---------|------|-------------|
| `web-frontend` | 3000 | Next.js web application (React, Tailwind CSS, IndexedDB) |
| `api-gateway` | 8000 | NGINX API Gateway routing `/api/` traffic to internal services |
| `inference-worker` | 8001 | Faster-Whisper STT (Speech-to-Text) |
| `nlp-processor` | 8002 | SudachiPy tokenizer + JMDict backend dictionary |
| `media-handler` | 8003 | yt-dlp + FFmpeg audio extraction |

## Development

If you want to run the Next.js frontend locally outside of Docker for development:

```bash
cd services/web-frontend
npm install
npm run dev
```

## Tech Stack

- **Frontend:** Next.js 16 / TypeScript / Tailwind CSS
- **Local Database:** IndexedDB (idb) for sub-millisecond dictionary lookups
- **API Gateway:** NGINX
- **STT Engine:** Faster-Whisper (CTranslate2) with GPU acceleration
- **NLP:** SudachiPy + SQLite
- **Media:** yt-dlp + FFmpeg
- **Orchestration:** Docker Compose

## License

MIT
