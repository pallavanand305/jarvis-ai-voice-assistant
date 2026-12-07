# Jarvis AI Voice Assistant

A voice-assistant web app with a FastAPI backend and a React (Vite + TypeScript) frontend.

## What it does

- **Backend (FastAPI)** exposes API routes for:
  - chat (`/api/chat`)
  - voice (`/api/voice`)
  - memory (`/api/memory`)
  - tools (`/api/tools`)
- Chat endpoint (`backend/app/routers/chat.py`) accepts a message + recent history, generates a response via the brain/LLM service layer, and stores conversation history.
- Includes Dockerfiles and a `docker-compose.yml` for running the stack.

## Tech stack

- Python, FastAPI, Uvicorn (backend)
- React, TypeScript, Vite (frontend)
- Docker / Docker Compose

## Project layout

- `backend/` – FastAPI app (`backend/main.py`, routers, services, models, tests)
- `frontend/` – React/Vite frontend
- `docker-compose.yml` – container orchestration
- `requirements.txt` – backend Python dependencies
- `.env.example` – environment variable template

## Setup

### Prerequisites

- Python 3.x
- Node.js + npm
- (Optional) Docker and Docker Compose

### Backend setup

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Configure environment:

```bash
copy .env.example .env
```

Run backend (from repo root, using the backend app module):

```bash
uvicorn backend.main:app --reload
```

### Frontend setup

```bash
cd frontend
npm install
npm run dev
```

## Run with Docker Compose

```bash
docker compose up --build
```

## Usage example

Send a chat request to the backend:

```bash
curl -X POST http://localhost:8000/api/chat/ ^
  -H "Content-Type: application/json" ^
  -d "{\"message\":\"Hello Jarvis\",\"language\":\"en\",\"history\":[]}"
```

## Tests

Backend tests (if pytest is installed in your environment):

```bash
pytest backend/tests
```

Frontend tests:

```bash
cd frontend
npm run test
```
