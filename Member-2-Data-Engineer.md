# Data Engineering

| Files to Own | Core Tools | Contains |
|---|---|---|
| `data/fetcher.py` - Data download | yfinance - Market data API | Downloads market data via yfinance  |
| `data/cleaner.py` - Data cleaning |  pandas + numpy - core processing | Handles missing values, computes log returns |
| `data/pipeline.py` - Pipeline runner | SQLite + SQLAlchemy - Simple DB layer | Runs fetcher cleaner saves to CSV/SQLite |
| `data/market.py` - SQLite | python-dotenc - Env/config mgmt | SQLite Database (gitignored, generated locally)m |
| `requirements.txt` - Dependency | pytest (basic) - pipeline testing | All Python dependencies in one place |
| | | Maintain pipeline, add tickers as needed |

---

## Your Tools

| Tool | Purpose | Install |
|------|---------|---------|
| `yfinance` | Download market data | already in requirements.txt |
| `pandas` + `numpy` | Data processing | already in requirements.txt |
| `SQLAlchemy` | Database access layer | already in requirements.txt |
| `python-dotenv` | Load `.env` config | already in requirements.txt |
| `pytest` | Test your pipeline | already in requirements.txt |

---

## How to Run Your Code

```bash
# Activate venv first
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Run the full pipeline (fetch -> clean -> save)
python data/pipeline.py

# Verify the database was created
python -c "import sqlite3; conn = sqlite3.connect('data/market.db'); print(conn.execute('SELECT COUNT(*) FROM returns').fetchone())"

# Run tests
python -m pytest data/
```

---

## Sprint Schedule

| Weeks | Task | Deliverable |
|-------|------|-------------|
| 1-2 | `fetcher.py` - download 10 tickers, 5 years | CSV saved locally, share sample with Member 1 |
| 3 | `cleaner.py` - returns computed, no NaNs | Clean returns DataFrame confirmed with Member 1 |
| 4 | `pipeline.py` - single command runs everything | `market.db` generated, schema shared with team |
| 5 | Expand to features table (lag returns, rolling vol) | `features` table added to DB for Member 1's forecaster |
| 6-7 | Incremental updates - only fetch new rows | `--update` flag on `pipeline.py` |
| 8 | Data quality report | `docs/data_quality.md` committed |
| 9-12 | Maintain pipeline, add tickers if needed | Always-green pipeline |

---

## Key Rules

1. **Never commit `market.db`** - it is gitignored for a reason. Everyone generates it locally.
2. **Never commit `.env`** - DB path and keys stay local.
3. **The returns schema is sacred** - `index=date, columns=tickers, values=log returns`. Changing it breaks Member 1 and Member 3.
4. **Announce schema changes in team chat** before committing them.
5. **When you add a package**, immediately pin it in `requirements.txt` and tell the team to re-run `pip install -r requirements.txt`.

---

## Dependencies

- You supply data to **Member 1** - they import returns from `market.db`
- You supply data to **Member 3** - `services.py` reads from `market.db`
- Share the DB schema with **both** by end of Week 4 at the latest