# AI Trip Optimizer

A full-stack, budget-constrained, AI-powered travel planning and adaptive trip monitoring platform. Sign up, set travel preferences, discover worldwide destinations dynamically, generate explainable day-by-day itineraries with live flights/trains/hotels, simulate "What-If" trip changes, and monitor real-time trip health with **TripPulse AI**.

- **Live Frontend (Vercel)**: https://ai-trip-optimizer-d9tz.vercel.app
- **Live Backend API (Render)**: https://ai-trip-optimizer.onrender.com ([Swagger Docs](https://ai-trip-optimizer.onrender.com/docs))

---

## Tech Stack

- **Frontend** — React + Vite + Tailwind CSS v4 (`react-router-dom`, `lucide-react`)
- **Backend** — FastAPI + Uvicorn + LangGraph multi-agent workflows
- **Database** — PostgreSQL (Supabase) with SQLAlchemy & Alembic migrations
- **Auth** — JWT with `bcrypt` password hashing + Google OAuth via Supabase
- **External Integrations** — Geoapify (geocoding, autocomplete, places), SerpApi (Google Flights, Google Hotels, top sights), RailCore (Indian Railways), OpenWeatherMap, Pexels

---

## Key Features

1. **Dynamic Destination Discovery & Preferences**
   - Worldwide autocomplete and live attraction discovery via Geoapify & SerpApi, enriched with regional RAG guides (`goa-guide.md`, `kerala-guide.md`, `mumbai-guide.md`, `varanasi-guide.md`).
   - Dynamic travel preference generation tailored to destination character.

2. **Budget-Constrained Multi-Agent Itinerary Generation**
   - LangGraph pipeline (`budget_planner -> destination -> hotels -> weather -> transport -> cost_validator -> itinerary`) with strict budget feasibility checks.
   - Multi-currency support (INR, USD, EUR, etc.) with both **full-trip totals** and **per-day / per-night** breakdowns.

3. **Flights, RailCore Trains & Nearby Transit Gateways**
   - Live flight schedules (multi-leg aware) and Indian Railways schedules.
   - Automatic **Nearby Airport & Railway Station Gateway** detection for destinations without commercial airports (e.g., Hampi, Manali, Ooty, Munnar, Rishikesh, Coorg, Gokarna, Darjeeling, Lonavala).

4. **TripPulse AI (Monitoring & Adaptive Re-Optimization)**
   - Real-time `0–100` Trip Health Score evaluating weather, budget, and active alerts.
   - Manual Disruption Simulation Mode (`heavy_rain`, activity cancellations, transport delays, budget alerts) clearly tagged as simulated.
   - Dynamic indoor/sheltered alternative discovery, approval-gated proposals, and versioned rollback (`trip_reoptimizations`).

5. **Explainable AI Itinerary**
   - Expandable **"Why Recommended?"** breakdown on every attraction card covering preference match, route/location suitability, budget fit, weather suitability, and time slot alignment—grounded in actual trip data.

6. **Smart Alternative Recommendation Engine**
   - Multi-factor weighted ranking (`preference`, `distance`, `budget`, `weather`, `time`) with duplicate prevention and budget filtering when replacing an activity.

7. **What-If Trip Simulation**
   - Non-destructive preview of hypothetical changes (add/remove days, adjust budget, switch Flight ↔ Train, remove/replace attractions, update preferences) with cost/feasibility comparison before clicking **Apply Changes**.

---

## Repo Layout

```
ai-trip-optimizer/
├── frontend/                  # React + Vite app (deployed on Vercel)
│   ├── app/                   # login, signup, auth-callback, dashboard, create-trip, trips, trip-details
│   ├── components/            # auth / common / itinerary / trip / trippulse
│   ├── hooks/ services/ lib/ types/
│   ├── public/                # favicon + destination imagery
│   └── vercel.json            # /api/* proxy to Render + SPA rewrites
├── backend/                   # FastAPI app (deployed on Render)
│   ├── app/                   # api, models, schemas, services, database, agents, rag, api_clients, workflows
│   └── tests/                 # unittest suite (advanced features, TripPulse, nearby transit, budget, currency, cache)
├── database/                  # Alembic migrations (0002_trippulse_and_budget.py) + seed.py
├── docs/                      # HLD, LLD, database-design, API-documentation
└── docker-compose.yml
```

---

## Quick Start (Docker)

```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- API docs: http://localhost:8000/docs

---

## Local Development

### 1. Database (PostgreSQL / Supabase)

Set `DATABASE_URL` in `backend/.env` to your Supabase PostgreSQL URL (or local Postgres):

```bash
# Local Postgres setup (optional)
sudo -u postgres psql -c "CREATE ROLE tripopt LOGIN PASSWORD 'tripopt';"
sudo -u postgres createdb -O tripopt tripopt
```

> Zero-setup alternative: set `DATABASE_URL=sqlite:///./dev.db` in `backend/.env`.

### 2. Backend

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env           # configure DATABASE_URL and API keys
.venv/bin/alembic upgrade head
.venv/bin/uvicorn app.main:app --reload --port 8000
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev                    # http://localhost:5173
```

The Vite dev server proxies `/api/*` and `/images/*` to `http://localhost:8000`.

---

## Running Tests

```bash
# Backend test suite
PYTHONPATH=backend ./backend/.venv/bin/python -m unittest discover backend/tests -v

# Frontend production build check
npm --prefix frontend run build
```

---

## Environment Variables

### Backend (`backend/.env`)

| Var | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL / Supabase connection URL |
| `SECRET_KEY` | JWT signing secret |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT expiry in minutes |
| `CORS_ORIGINS` | Allowed frontend origins (comma-separated) |
| `SUPABASE_URL` / `SUPABASE_KEY` | Supabase project URL & key (for Google OAuth verification) |
| `GEOAPIFY_API_KEY` | Geocoding, destination autocomplete, and live places |
| `SERPAPI_API_KEY` | Live Google Flights, Google Hotels, and top sights |
| `OPENWEATHERMAP_API_KEY` | Live 5-day weather forecasts |
| `PEXELS_API_KEY` | Dynamic destination photography & image caching |
| `RAILCORE_API_KEY` | Indian Railways station & train schedules |
| `OPENAI_API_KEY` | Optional — LLM / RAG embeddings |

### Frontend (`frontend/.env`)

| Var | Purpose |
| --- | --- |
| `VITE_API_URL` | Backend base URL (defaults to `/api`, proxied in dev & via `vercel.json`) |
| `VITE_SUPABASE_URL` | Supabase project URL (Google OAuth) |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable/anon key (Google OAuth) |
