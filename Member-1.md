# Member 1 - Financial Modeling
Files to Own           | Core Tools            | Weekly Deliverable Focus (for 
                       |                       | every two weeks)
-------------------------------------------------------------------------------
models/ewma.py - EWMA  | pandas + numpy - Data | ewma.py + garch.py working on  
volatility             | manipulation          | real data                     
-------------------------------------------------------------------------------
models/garch.py -      | arch - GARCH models   | var.py + es.py using vol
GARCH(1.1)             |                       | estimates
-------------------------------------------------------------------------------
models/forecaster.py - | XGBoost - Gradient    | backtest.py - VaR breach 
XGBoost forecaster     | boosting              | analysis
-------------------------------------------------------------------------------
models/backtest.py -   | matplotlib - Quick    | Compate all vol methods,
backtesting logic      | plots                 | write findings
-------------------------------------------------------------------------------
experiments/           | Jupyter Lab - Model   | Polish and help with 
Research & plots       | exploration           | integration

models/
|- ewma.py: EWMA volatility estimator
|- garch.py: GARCH(1.1) wrapper using arch library
|- forecaster.py: XGBoost / Random forest vol forecasting
|- var.py: Parametric & Historical VaR + Expected Shortfall
|- backtest.py: VaR breach counting and test statistics

