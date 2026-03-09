# Member 1 - Financial Modeling

| Files to Own | Core Tools | Weekly Deliverable Focus (for every two weeks) |
|---|---|---|
| `models/ewma.py` - EWMA volatility | pandas + numpy - Data manipulation | `ewma.py` + `garch.py` working on real data |
| `models/garch.py` - GARCH(1,1) | arch - GARCH models | `var.py` + `es.py` using vol estimates |
| `models/forecaster.py` - XGBoost forecaster | XGBoost - Gradient boosting | `backtest.py` - VaR breach analysis |
| `models/backtest.py` - backtesting logic | matplotlib - Quick plots | Compare all vol methods, write findings |
| `experiments/` - Research & plots | Jupyter Lab - Model exploration | Polish and help with integration |

| models/| Contains |
|---|---|
| ewma.py | EWMA volatility estimator |
| garch.py | GARCH(1.1) wrapper using arch library |
| forecaster.py | XGBoost / Random forest vol forecasting |
| var.py | Parametric & Historical VaR + Expected Shortfall |
| backtest.py | VaR breach counting and test statistics |