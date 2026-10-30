# Shadow Lens

Shadow Lens helps people work out what to do after an incident. The first version
focuses on **online financial fraud in India**: the user describes what happened,
and the application will produce a source-linked action plan covering what to do
now, what evidence to preserve, where to report, and when to seek professional help.

> **Status: Day 1 of 7, foundation only.** The incident description form exists,
> but incident analysis is not implemented yet. Nothing a user types is sent anywhere.

Shadow Lens provides general information. It is not legal advice.

## Structure

- `backend/` is a FastAPI service (Python). It will hold the analysis pipeline,
  the knowledge base and the validation checks.
- `frontend/` is a Next.js application (TypeScript, Tailwind CSS).
- `docs/` holds design decisions, starting with the design system.

The backend keeps no user data. The browser will hold the state of a case and send
it with each request.

## Requirements

- Python 3.11 or newer
- Node.js 20.9 or newer

## Run the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
cp .env.example .env               # Windows: copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

Health check: <http://localhost:8000/api/health>
API documentation (development only): <http://localhost:8000/docs>

## Run the frontend

```bash
cd frontend
cp .env.example .env.local         # Windows: copy .env.example .env.local
npm install
npm run dev
```

Open <http://localhost:3000>. Restart `npm run dev` after changing `.env.local`.

## Run the checks

```bash
cd backend && pytest
cd frontend && npm run lint && npx tsc --noEmit && npm run build
```

## Configuration

| File | Variable | Purpose |
|---|---|---|
| `backend/.env` | `APP_ENV` | `development` or `production` |
| `backend/.env` | `ALLOWED_ORIGINS` | Comma-separated browser origins allowed to call the API |
| `frontend/.env.local` | `NEXT_PUBLIC_API_BASE_URL` | Backend address. This value is visible to anyone using the site, so never put secrets here |

## Known limitations

- Incident analysis, retrieval and the action plan are not implemented yet.
- The design system and its colour contrast have not been audited with real users.
