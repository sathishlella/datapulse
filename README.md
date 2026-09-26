# DataPulse

Real-time financial transaction monitoring with dual-method anomaly detection.

Streams simulated transactions over a WebSocket and flags anomalies as they
arrive, rather than in a nightly batch job — the difference between catching
a spike while it's happening and catching it in tomorrow's report.

## How it works

- **Live stream** (`/ws/transactions`) — a WebSocket endpoint pushes each
  simulated transaction to connected clients as it's scored.
- **Anomaly detection** — `AnomalyDetector` runs two independent methods
  (Z-score and IQR) over a rolling window of the last 1,000 transactions,
  and only flags a transaction as anomalous when **both methods agree** —
  a deliberate choice to cut single-method false positives, at the cost of
  a ~30-transaction warm-up period before it starts flagging at all.
- **Stats API** (`/api/stats`) — total transaction count, anomaly count and
  rate, and the most recent 20 transactions, for a dashboard summary view
  independent of the live stream.

## Architecture

Two-service split, deployed independently (see `render.yaml`):

- **Backend** — FastAPI, WebSocket streaming, SQLAlchemy persistence of
  every scored transaction.
- **Frontend** — React + TypeScript + Vite, consumes the WebSocket for the
  live feed and the REST endpoint for summary stats.

## Tech stack

Python, FastAPI, WebSockets, SQLAlchemy · React, TypeScript, Vite

## Running locally

```bash
# backend
cd backend
pip install -r requirements.txt
cp ../.env.example .env   # DATABASE_URL, CORS_ORIGINS
uvicorn app.main:app --reload

# frontend
cd frontend
npm install
npm run dev
```

`render.yaml` defines a two-service Render deployment (API + static frontend)
if you want to host it; it isn't currently deployed anywhere public. The
transaction stream is a simulator, not a real payments feed.
