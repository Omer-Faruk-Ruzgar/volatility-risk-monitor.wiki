# Backend Engineering part

| Files to Own | Core Tools | Contains  |
|---|---|---|
| `backend/main.py` - App + CORS setup | FastAPI - API framework | FastAPI app setup, CORS, app configt |
| `backend/routes.py` - All endpoints | Uvicorn - ASGI server | All API endpoints in one file |
| `backend/schemas.py` - Data shapes | Pydantic v2 - validation layer | Pydantic request/response shapes |
| `backend/services.py` - model bridge | requests (internatl) - HTTP calls | Calls model functions, formats results for API |
| `backend/test_api.py` - Basic tests  | pytest + httpx - Endpoint tests | 5-8 basic pytests for endpoints |
| .env.example - Secrets template | | polish endpoints, help with Member 4 (frontend) integration |

---

## Your Tools

| Tool | Purpose | Install |
|------|---------|---------|
| `FastAPI` | API framework | will added in requirements.txt |
| `Uvicorn` | Runs FastAPI locally | will added in requirements.txt |
| `Pydantic v2` | Request/response validation | comes with FastAPI |
| `pytest` + `httpx` | Test your endpoints | will added in requirements.txt |
| `python-dotenv` | Load `.env` config | will added in requirements.txt |

---

## How to Run Your Code

```bash
# Activate venv first
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Start the API server
uvicorn backend.main:app --reload
# -> Running at http://localhost:8000
# -> Auto-docs at http://localhost:8000/docs  - open this in browser

# Run tests
python -m pytest backend/test_api.py -v

# Test an endpoint manually
curl http://localhost:8000/health
curl http://localhost:8000/api/assets
```

---

## Sprint Schedule

| Weeks | Task | Deliverable |
|-------|------|-------------|
| 1–2 | `main.py` skeleton + `/health` endpoint | Server running, `/health` returns 200 |
| 2 | `schemas.py` - share with Member 4 | Schemas committed, Member 4 confirms shapes |
| 3–4 | `/assets` + `/returns` endpoints | Both endpoints live, 3 tests passing |
| 5–6 | `/volatility` endpoint | Returns EWMA + GARCH + forecast JSON |
| 6–7 | `/var` + `/es` endpoints | VaR and ES time series accessible |
| 7–8 | `/backtest` endpoint + more tests | Backtest results served, 6+ tests passing |
| 9–12 | Polish, error handling, help Member 4 | All endpoints stable for final demo |

---

## Key Rules

1. **`schemas.py` is the contract with Member 4** - agree on it in Week 2, don't change shapes without telling them.
2. **`services.py` never contains math** - it only calls Member 1's functions and formats output.
3. **If Member 1's code isn't ready** - return hardcoded mock data from `services.py` so Member 4 can keep building.
4. **Every endpoint must have a test** before merging to `develop`.
5. **CORS must always allow `localhost:8501`** - otherwise Member 4's Streamlit app can't reach you.

---

## Dependencies

- You receive functions from **Member 1** - import from `models/`
- You receive data from **Member 2** - read from `data/market.db`
- **Member 4** calls your endpoints - share `/docs` URL with them immediately
- Agree with Member 4 on response shapes in `schemas.py` by **end of Week 2**
