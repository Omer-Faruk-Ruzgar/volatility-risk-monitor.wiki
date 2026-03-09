# AI Volatility Forecasting Platform — Wiki

Welcome to the team wiki. This is your **primary reference** throughout the project.  
Read your own member page before writing any code.

---

## Quick Navigation

| Page | Who Should Read It |
|------|--------------------|
| [Setup Guide](Setup-Guide) | **Everyone — read this first** |
| [Member 1 - Financial Modeling part](Member-1-Financial-Modeling-Lead) | Member 1 |
| [Member 2 - Data Engineering](Member-2-Data-Engineer) | Member 2 |
| [Member 3 - Backend Engineering](Member-3-Backend-Engineer) | Member 3 |
| [Member 4 - Frontend Engineering](Member-4-Frontend-Engineer) | Member 4 |
| [Integration Guide](Integration-Guide) | Everyone — read in Week 4 |
| [Weekly Rhythm & Git Rules](Weekly-Rhythm-and-Git-Rules) | Everyone |

---

## Project Structure at a Glance

```
volatility-platform/
├── data/
│   ├── fetcher.py        ← Member 2
│   ├── cleaner.py        ← Member 2
│   └── pipeline.py       ← Member 2
├── models/
│   ├── ewma.py           ← Member 1
│   ├── garch.py          ← Member 1
│   ├── forecaster.py     ← Member 1
│   ├── var.py            ← Member 1
│   └── backtest.py       ← Member 1
├── backend/
│   ├── main.py           ← Member 3
│   ├── routers.py        ← Member 3
│   ├── schemas.py        ← Member 3
│   ├── services.py       ← Member 3
│   └── test_api.py       ← Member 3
├── frontend/
│   ├── app.py            ← Member 4
│   ├── components.py     ← Member 4
│   └── api_client.py     ← Member 4
├── .env.example
├── .gitignore
└── requirements.txt
```

---

## How to Run the Full System

> Run these in three separate terminal windows.

**Terminal 1 — Data Pipeline**
```bash
python data/pipeline.py
```

**Terminal 2 — Backend API**
```bash
uvicorn backend.main:app --reload
# Runs at http://localhost:8000
# Auto-docs at http://localhost:8000/docs
```

**Terminal 3 — Dashboard**
```bash
streamlit run frontend/app.py
# Runs at http://localhost:8501
```

---

## Team Contacts & Roles

| Member | Role | Files Owned |
|--------|------|-------------|
| Member 1 | Financial Modeling Lead | `models/` |
| Member 2 | Data Engineer | `data/`, `requirements.txt` |
| Member 3 | Backend Engineer | `backend/`, `.env.example` |
| Member 4 | Frontend Engineer | `frontend/` |

> **Rule:** You can read and call anyone's files. You only edit your own files — unless you ask first.