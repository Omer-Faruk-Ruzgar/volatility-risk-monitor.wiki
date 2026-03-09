# Member 1 - Financial Modeling

| Files to Own | Core Tools | Contains
|---|---|---|
| `models/ewma.py` - EWMA volatility | pandas + numpy - Data manipulation | EWMA volatility estimator |
| `models/garch.py` - GARCH(1,1) | arch - GARCH models | GARCH(1.1) wrapper using arch library|
| `models/forecaster.py` - XGBoost forecaster | XGBoost - Gradient boosting | XGBoost / Random forest vol forecasting |
| `models/backtest.py` - backtesting logic | matplotlib - Quick plots | Parametric & Historical VaR + Expected Shortfall |
| `experiments/` - Research & plots | Jupyter Lab - Model exploration | VaR breach counting and test statistics |

---

## Sprint Schedule

| Weeks | Task | Deliverable |
|-------|------|-------------|
| 1–2 | `ewma.py` + `garch.py` on real data | Notebook: EWMA vs GARCH chart on 2 tickers |
| 3–4 | `var.py` - VaR and ES using vol estimates | `var.py` working, tested against Member 2's DB |
| 5–6 | `forecaster.py` - XGBoost trained | Eval notebook: beats naive baseline |
| 7–8 | `backtest.py` - breach analysis | Kupiec test results for all 3 vol methods |
| 9–10 | Compare all methods, write findings | Comparison table in `experiments/` |
| 11–12 | Polish + help with integration | Clean functions, no broken imports |

---


## How to Run Your Code

```bash
# Activate venv first
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Open Jupyter for research
jupyter lab

# Run a quick test on your functions
python -m pytest models/

# Test a single file manually
python models/ewma.py
```

---


## Key Rules

1. **Every function takes a `pd.Series`, returns a `pd.Series`** - this makes Member 3's job easy.
2. **Always annualise volatility** - multiply daily vol by `√252`.
3. **Keep experiments in `experiments/`** - don't put notebook-style code inside `models/`.
4. **Tell Member 3 before changing a function signature** - they import your code and will break silently.
5. **If a function is longer than 40 lines**, it probably needs to be split into two.

---