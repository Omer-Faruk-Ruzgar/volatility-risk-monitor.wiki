# Backend Engineering part

| Files to Own | Core Tools | Weekly Deliverable Focus (for every two weeks) |
|---|---|---|
| `backend/main.py` - App + CORS setup | FastAPI - API framework | main.py + routers.py skeleton, /health endpoint |
| `backend/routes.py` - All endpoints | Uvicorn - ASGI server | schemas.py - agree response format with Member 4 (frontend) |
| `backend/schemas.py` - Data shapes | Pydantic v2 - validation layer | /returns and /volatility endpoints live |
| `backend/services.py` - model bridge | requests (internatl) - HTTP calls | /var and /es endpoints using M1's models |
| `backend/test_api.py` - Basic tests  | pytest + httpx - Endpoint tests | /backtest enpoint + test-api.py coverage |
| .env.example - Secrets template | | polish endpoints, help with Member 4 (frontend) integration |

| backend/ | Contains |
|---|---|
| main.py | FastAPI app setup, CORS, app config |
| routers.py | All API endpoints in one file |
| schemas.py | Pydantic request/response shapes |
| services.py | Calls model functions, formats results for API |
| tes_api.py | 5-8 basic pytests for endpoints |