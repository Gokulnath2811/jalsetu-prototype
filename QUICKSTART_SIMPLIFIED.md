# JalSetu — Simplified Project Bundle

This ZIP combines the JalSetu frontend and backend in one project folder.
It keeps the application source, API, database setup, and required configuration,
while omitting automated test folders and extra development-only files.

## Requirements
- Python 3.10+
- Node.js 18+ and npm

## Run the backend
From the extracted `jalsetu-main` folder:

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r backend/requirements.txt
python backend/seed_data.py
uvicorn app.main:app --app-dir backend --reload --host 0.0.0.0 --port 8000
```

## Run the frontend
Open a second terminal:

```bash
cd frontend
npm install
npm run dev -- --host 0.0.0.0
```

Open the local URL printed by Vite (usually http://localhost:5173).
The frontend may require the backend API to be running.

## Included
- React/Vite frontend and UI components
- FastAPI backend, API routes, models, schemas, and services
- Database migrations and seed data
- Docker Compose configuration

## Note
This is a simplified source-code bundle, not a pre-installed Android APK.
