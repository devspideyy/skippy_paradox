<h1 align="center"><img src="docs/images/banner.svg" width="100%" alt="Skiffy"></h1>

<p align="center"><b>Code together in the browser: share a six-character room code and start editing.</b></p>

<p align="center">
  <a href="https://skiffy-lilac.vercel.app"><b>Live demo</b></a> ·
  <a href="#run-it-locally">Run it</a> ·
  <a href="DEPLOYMENT.md">Deploy it</a>
</p>

<p align="center">
  <a href="https://github.com/devspideyy/skippy_paradox/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/devspideyy/skippy_paradox/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149eca">
  <img alt="Yjs" src="https://img.shields.io/badge/sync-Yjs%20CRDT-f5a623">
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FastAPI-009688">
</p>

![Two people editing the same Python file, with the teammate's cursor visible](docs/images/live-editing.png)

## Why

Pairing on code usually means installing an extension, signing in and setting up a workspace. With Skiffy the host makes a room, shares the code and approves who joins.

## Features

- **Live editing** with every teammate's cursor. Yjs merges changes, so two people can type on the same line without losing work.
- **Private rooms.** The host approves each person before they get in.
- **Chat and voice** inside the room.
- **GitHub import and push**, so you can bring in a repo and send changes back.
- **Run code** from the built-in terminal.
- **AI agent panel** for OpenRouter or Ollama. Everyone in the room can follow what it does.

## How it works

```mermaid
flowchart LR
  U["Browser<br/>React, Monaco, Yjs"] -- "/room: JSON<br/>join, approve, chat, voice" --> S[Socket server<br/>Node.js]
  U -- "/doc: binary<br/>text and cursors" --> S
  U -- REST --> A[API<br/>FastAPI]
  A --> G[GitHub]
  A --> R[Code runner]
  A --> H[AI agent worker]
```

Each room uses two WebSocket channels, so heavy document traffic never slows down chat or join requests. Each shared file has its own Yjs document.

## Run it locally

You need Node.js 18 or newer and Python 3.10 or newer. Start each part in its own terminal.

**1. API, on port 8100**

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn main:app --port 8100
```

**2. Socket server, on port 4100**

```bash
cd backend-socket
npm install
PORT=4100 npm start             # PowerShell: $env:PORT=4100; npm start
```

**3. Frontend, on port 3100**

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3100` in two browser windows, create a room in one and join from the other.

GitHub import needs a GitHub OAuth app. Copy `backend/.env.example` to `backend/.env` and add its ID and secret. Never commit `.env` files.

## Project layout

```
frontend/         React, Vite, Monaco and Yjs client
backend/          FastAPI: GitHub login, code runner, AI agent bridge
backend-socket/   WebSocket server for rooms, documents, chat and voice
```

## Current limits

- The AI agent runs from a separate `Skippy_harness` package that is **not in this repo yet**, so that panel can't run from a fresh clone.
- Rooms live in memory. They end when the socket server restarts.
- If the online code runner is unavailable, the API runs code on its own machine without a sandbox. Keep remote access behind the access token.

## Team

Built by **Team Ascension** for the Open Innovation track: [Debaditya Majumder](https://github.com/devspideyy) and [Arnab](https://github.com/Arnab-apk).
