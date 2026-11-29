# Profit-Taking Cascade Hypothesis

## The idea

This project studies whether a sharp rise in a stock can be followed by a self-reinforcing decline. After a fast rally, some holders may sell to lock in gains. If buyers do not absorb that supply, weakening momentum, support breaks, stop-loss exits, and changing expectations could add further selling pressure. The price may then move back toward a consistently defined pre-rally reference level.

For example, a stock that rises from $100 to $110 and then pulls back 2% from its peak is trading at $107.80. That pullback might be the start of a larger reversal, or it might be a normal pause before the uptrend resumes. The initial price pattern alone cannot tell those outcomes apart.

"Profit-taking cascade" is a descriptive name for this proposed mechanism, not an established standalone indicator. This project tests the hypothesis rather than assuming it is true.

## Research questions

- After a defined rally and retracement, do prices fall more often or farther when there is additional evidence of weakness?
- Do confirmation features such as a short-term support break add information beyond the price pattern alone?
- How do results change across assets, market regimes, bar intervals, and event thresholds?
- Do any observed effects remain after realistic execution costs and out-of-sample testing?

## First experiment

Start with a small, reproducible event study on liquid stocks and historical OHLCV bars. The accompanying research note suggests a simple first definition: a rally of at least 10% from a rolling local low within a fixed window, followed by a retracement of at least 2% from the rally peak. Freeze those definitions before measuring outcomes.

For each qualifying event, record forward returns at fixed horizons, whether price reaches the pre-rally reference level, time to that level, and the maximum adverse and favorable moves. Compare events with pre-defined confirmation (for example, a close below recent support) against unconfirmed events. Relative volume and broad-market or sector returns can provide context; volume alone does not identify whether buyers or sellers were more aggressive.

Use only information available at the signal time to define an event. For any simulated entry, use the next bar's open or another clearly documented executable-price assumption. Keep a time-ordered holdout set and account for spreads, slippage, fees, and short-borrow costs before drawing conclusions. Thresholds should be tested across volatility regimes rather than treated as universal.

## Suggested platform

Use [QuantConnect](https://www.quantconnect.com/) for the visible research and backtesting workflow. Its browser-based Research environment uses Jupyter notebooks for exploring and charting historical data; its LEAN engine runs strategy backtests and presents trade and performance results in the web interface. Start by testing event definitions in Research, then move the frozen rules into a Python algorithm. Review dataset and cloud-resource pricing before choosing data sources.

## Important limits

- A historical association is not proof of the proposed investor behavior or a reliable future edge.
- Price and volume bars do not reveal every participant's intent or full order flow.
- A short position can have theoretically unlimited losses; borrow availability and borrow costs also matter.
- The starter code is for education and historical research. It does not place orders or recommend trades.

## Project files

- [`profit_taking_cascade_research_note.pdf`](../profit_taking_cascade_research_note.pdf): original hypothesis and proposed experiment.

The template's default thresholds are demonstration settings only. Review and freeze project-specific definitions before evaluating results.