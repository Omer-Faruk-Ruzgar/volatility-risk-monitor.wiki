# Data Engineering

# Member 1 - Financial Modeling

| Files to Own | Core Tools | Weekly Deliverable Focus (for every two weeks) |
|---|---|---|
| `data/fetcher.py` - Data download | yfinance - Market data API | fetcher.py downloads 5 tickers, 5 years |
| `data/cleaner.py` - Data cleaning |  pandas + numpy - core processing | cleaner.py - Returns, missing value handling |
| `data/pipeline.py` - Pipeline runner | SQLite + SQLAlchemy - Simple DB layer | pipeline.py - single command runs everything |
| `data/market.py` - SQLite | python-dotenc - Env/config mgmt | Add SQLite storage, share DB schema with team |
| `requirements.txt` - Dependency | pytest (basic) - pipeline testing | Add daily update scheduling (manual cron) |
| | | Maintain pipeline, add tickers as needed |

| data/| Contains |
|---|---|
| fetcher.py | Downloads market data via yfinance |
| cleaner.py | Handles missing values, computes log returns |
| pipeline.py | Runs fetcher cleaner saves to CSV/SQLite |
| market.py | SQLite Database (gitignored, generated locally) |
| requirements.txt | All Python dependencies in one place |