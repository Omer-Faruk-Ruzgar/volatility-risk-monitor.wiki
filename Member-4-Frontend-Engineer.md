# Frontend Engineering part

| Files to Own | Core Tools | Contains |
|---|---|---|
| `frontend/app.py` - Main Streamlit app | Python dashboard | Streamlit app - all pages and charts |
| `frontend/components.py` - Reusable UI helpers | Plotly (via Stramlit) | Reusable charts/UI helper function |
| `frontend/api_client.py` - Backend API client | Call backend API | Calls backend endpoints with requests library |

> Keep `app.py` under 150 lines by moving chart logic into `components.py`.

---

## Your Tools

| Tool | Purpose | Install |
|------|---------|---------|
| `Streamlit` | Python dashboard framework | will added in requirements.txt |
| `Plotly` | Interactive charts | will added in requirements.txt |
| `requests` | Call the backend API | will added in requirements.txt |
| `pandas` | Format API data for display | will added in requirements.txt |

---

## How to Run Your Code

```bash
# Activate venv first
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Start the dashboard
streamlit run frontend/app.py
# -> Opens automatically at http://localhost:8501

# The backend must also be running for real data:
# In a separate terminal: uvicorn backend.main:app --reload
```

---

## Sprint Schedule

| Weeks | Task | Deliverable |
|-------|------|-------------|
| 1-2 | `app.py` scaffold - sidebar + 4 empty pages | Streamlit app runs at localhost:8501 |
| 2 | `api_client.py` - all 5 functions with mock data | Functions return correct dict shapes |
| 3 | Returns page - live chart from `/returns` endpoint | Real returns chart working |
| 4 | `components.py` - extract chart helpers | `app.py` under 150 lines |
| 5-6 | Volatility page - 3-method comparison chart | `volatility_chart` showing EWMA/GARCH/Forecast |
| 7-8 | Risk Metrics page - VaR chart + breach markers | Breach markers visible on chart |
| 8 | Backtest page - results table | `backtest_table` showing pass/fail |
| 9-12 | Polish UI, error handling, confidence slider | Final demo-ready dashboard |

---

## Key Rules

1. **`api_client.py` is your only connection to the backend** - never call `requests` directly in `app.py`.
2. **If the backend isn't ready** - put mock data in `api_client.py`, not in `app.py` or `components.py`.
3. **Keep `app.py` under 150 lines** - if it grows, move logic to `components.py`.
4. **Never import from `models/` directly** - everything comes through the API.
5. **Tell Member 3 immediately** if an endpoint returns unexpected data - don't silently work around it.

---

## Dependencies

- You call **Member 3's** API endpoints - agree on response shapes in `schemas.py` by end of Week 2
- You never import from `models/` or `data/` directly - the backend is your only data source
- Share your screen every Friday - the team needs to see the dashboard progressing