# Frontend Engineering part

| Files to Own | Core Tools | Weekly Deliverable Focus (for every two weeks) |
|---|---|---|
| `frontend/app.py` - Main Streamlit app | Python dashboard | app.py scaffold - sidebar + page routing |
| `frontend/components.py` - Reusable UI helpers | Plotly (via Stramlit) | `api_client.py` connects to Member 3's /returns endpoint |
| `frontend/api_client.py` - Backend API client | Call backend API | Returns line chart working with real data |
| | pandas (display) - Tables & data | Volatility comparison chart (EWMA vs GARCH) |
| | | VaR / ES over time chart + breach markers |
| | | Backtest page, portfolio selector, final polish |

| frontend/ | Contains |
|---|---|
| app.py | Streamlit app - all pages and charts |
| components.py | Reusable charts/UI helper function |
| api_client.py | Calls backend endpoints with requests library |