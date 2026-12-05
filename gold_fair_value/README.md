# Gold Fair-Value Model

## Research idea

Estimate a conditional fair value for gold from economic and market variables, then measure whether deviations from that estimate contain useful forward-looking information. The motivating hypothesis is that gold's price may respond to a changing combination of real interest rates, the US dollar, inflation expectations, and demand for defensive assets. A model should describe uncertainty, not claim that gold has one permanent intrinsic value.

The original trading sketch is to consider a long position when market price is below model value and a short position when it is above. That rule is only a hypothesis. A price gap can persist or widen, and an estimated fair value can be wrong or unstable.

## Questions to test

- Which variables add information beyond gold's own recent price and volatility?
- Does a valuation gap predict returns at any prespecified horizon, after costs?
- Are the relationship and its uncertainty stable across monetary and market regimes?
- Does a simple, interpretable model perform as well as a more complex alternative?

## First experiment

Choose a liquid gold proxy and a fixed observation frequency. Align gold prices with timestamped explanatory series such as inflation expectations, real yields, currency measures, and a broad risk measure. Document units, release times, revisions, missing observations, and any futures-roll convention.

Fit a small baseline model using only data that would have been available at each prediction date. Use expanding or rolling time-series training windows, and reserve a final chronological holdout period. Record the model estimate, prediction interval, residual, and subsequent returns at fixed horizons. Compare a valuation-gap signal with a no-signal benchmark and simple trend or mean-reversion baselines.

Only test trading rules after the predictive experiment is defined. Set position sizing, rebalance timing, spread, slippage, financing, and shorting assumptions in advance. Report results by regime and include uncertainty; do not select a model solely by its best backtest.

## Limits

Economic releases can be revised or published after the market close. A backtest that uses revised data or same-day information before its release will overstate what was knowable. Correlation with a predictor does not establish a causal valuation mechanism, and a short position can lose substantially if the price continues to rise.
