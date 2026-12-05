# Cross-Asset Relationships

## Research idea

Investigate whether relationships among assets change over time, including the observation that Bitcoin may weaken while gold strengthens. The goal is to establish whether a relationship is repeatable, timely, and useful for forecasting or risk management—not to assume that one asset causes the other to move.

## Questions to test

- Are return, volatility, or drawdown relationships between selected assets stable?
- Does one market consistently lead another at an actionable horizon?
- Do relationships change during inflation shocks, liquidity stress, or other defined regimes?
- Does a relationship provide information beyond each asset's own history and common risk factors?

## First experiment

Start with synchronized daily returns for a small, preselected set of assets, such as Bitcoin and a gold proxy. Specify the exchange timezone, daily close convention, weekend treatment, stale-price handling, and gold instrument. Analyze returns rather than unrelated nominal price levels.

Estimate rolling correlations and lagged predictive relationships using only past data. Test whether any apparent lead-lag effect survives controls for broad dollar, rates, and equity-market movements, and whether it is present in a chronological holdout. Use placebo lags and alternative data alignment as checks. If a signal appears useful, evaluate it with explicit execution delays, costs, and realistic trading hours.

## Limits

Correlation is not causation. Different trading calendars and asynchronous closes can create apparent lead-lag patterns. Frequent searching across pairs, lags, and windows increases false discoveries; keep an experiment log and correct interpretation for that search.
