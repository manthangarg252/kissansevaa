# KissanSevaAI — Backend API Service

Self-hosted Node.js / Express (`4.21.2`) + MongoDB (`Mongoose 8.9.0`) REST API powering authentication, crop & livestock AI orchestration, weather/market feeds, scheme discovery, crop planning, and offline batch synchronization.

---

## Environment Configuration

Copy the template and provide valid secrets (never commit `.env`):

```bash
cp .env.example .env
```

Required variables:
- `JWT_SECRET` — Strong secret required at startup (`server.js` exits on missing secret).
- `MONGO_URI` — MongoDB connection string (defaults to persistent local `mongodb://localhost:27017/kissansevaai`).
- `ML_SERVICE_URL` — FastAPI ML service endpoint (`http://127.0.0.1:8000` locally, `http://ml-service:8000` in Docker).
- `GEMINI_API_KEY`, `GEMINI_MODEL` (`gemini-3-flash-preview`) — Google Gemini AI integration via `@google/genai`.
- `DATA_GOV_IN_API_KEY` — Government of India AGMARKNET mandi API key (gracefully degrades to cached/seeded listings when rate-limited).

---

## Running Locally

```bash
npm install

# Persistent local MongoDB (preserves farmer data in backend/data/db)
DEV_PORT=5050 npm run dev:persistent

# Ephemeral in-memory MongoDB (isolated dev/test mode)
npm run dev:memory
```

---

## API Endpoints

| Prefix | Purpose |
| --- | --- |
| `GET /health` | Service & MongoDB readiness (`200` connected, `503` degraded) |
| `/api/auth` | Farmer signup, login (JWT + bcryptjs), profile & farm location persistence |
| `/api/crop` | Crop leaf analysis (forwards to FastAPI DINOv2+FAISS), history, optional Gemini Second Opinion |
| `/api/livestock` | Safety-first veterinary triage, deterministic red-flag escalation (`1962`), antibiotic withholding |
| `/api/weather` | Live Open-Meteo current conditions, 7-day forecast, spraying advisories & cache |
| `/api/market` | Live AGMARKNET mandi rates (`arrivalDate`), spread comparison, favorites |
| `/api/schemes` | Curated bilingual (EN/HI) scheme catalog (`2026.11`, 10 schemes), eligibility check, bookmarks |
| `/api/planner` | Farm crop plan generation, 7-day task schedules, completion & inline editing (`PATCH`) |
| `/api/chat` | Multi-turn farmer chatbot grounded in profile, live weather, mandi & crop history |
| `/api/carbon` | Farm carbon sequestration estimation & sustainable practice guidance |
| `/api/loans` | Loan comparison, EMI calculator & credit advisory |
| `/api/traders` | Verified buyer & trader directory |
| `/api/iot` | IoT sensor readings & threshold alerts |
| `/api/extract-fields` | AI-assisted structured voice field extraction fallback |
| `/api/sync` | Offline WorkManager batch synchronization (`POST /api/sync/batch`) |
| `/api/ai` | Gemini usage telemetry, quota status & configuration diagnostics |
| `/api/integrations/call-agent` | Optional external voice call-agent integration contract |

---

## Testing

All tests run in isolated in-memory mode (`NODE_ENV=test`) and never consume live Gemini quota:

```bash
NODE_ENV=test node --test tests/*.test.js
```
