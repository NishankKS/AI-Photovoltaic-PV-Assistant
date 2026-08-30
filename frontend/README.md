# KI-PV-Assistent — Frontend (Next.js)

See the [root README](../README.md) for the project overview, architecture, and full setup
(backend + frontend together).

## Setup

```bash
npm install
cp .env.example .env.local
npm run dev      # http://localhost:3000
```

Runs fully with an empty `.env.local` — every variable is optional. See
[`.env.example`](.env.example) for what each one does and exactly what happens when it's absent
(backend URL, Google Solar/Maps keys).

Expects the backend running on `http://localhost:8000` (override with `NEXT_PUBLIC_API_URL`).
