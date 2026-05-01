# Real-time AI Voice Assistant (Full Stack)

Production-ready starter with:

- Frontend: Next.js + Tailwind CSS
- Backend: Node.js + Express
- Real-time transport: WebSocket (`ws`)

## Project Structure

- `frontend` - Next.js UI with a Start Listening button and live status indicator
- `backend` - Express API and WebSocket server

## Prerequisites

- Node.js 20+
- npm 10+

## Run Locally

### 1) Start backend

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

Backend runs on `http://localhost:8080` by default.

### 2) Start frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:3000`.

## Environment

### Backend (`backend/.env`)

- `PORT` - backend HTTP/WebSocket port (default `8080`)
- `CLIENT_ORIGIN` - CORS origin for frontend (default `http://localhost:3000`)
- `DEEPGRAM_API_KEY` - Deepgram API key for real-time speech-to-text
- `OPENAI_API_KEY` - OpenAI API key for GPT responses
- `ELEVENLABS_API_KEY` - ElevenLabs API key for text-to-speech
- `ELEVENLABS_VOICE_ID` - optional ElevenLabs voice id (defaults to `21m00Tcm4TlvDq8ikWAM`)

### Frontend (`frontend/.env.local` optional)

- `NEXT_PUBLIC_WS_URL` - websocket URL (default `ws://localhost:8080`)
- `NEXT_PUBLIC_API_URL` - backend API URL (default `http://localhost:8080`)

## Production

### Frontend

```bash
cd frontend
npm run build
npm run start
```

### Backend

```bash
cd backend
npm run start
```

## Included Features

- Basic homepage UI
- `Start Listening` button
- Live status indicator (`Idle` / `Listening`)
- Live Deepgram transcription from microphone audio
- `/chat` endpoint using GPT with rolling memory (last 5 messages)
- AI reply text-to-speech via ElevenLabs with automatic playback
- WebSocket client/server integration
- Security and observability middleware (`helmet`, `cors`, `morgan`)
- Health endpoint at `GET /health`
