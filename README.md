# Trading Algorithms

Research projects and systematic trading experiments.

## Research projects

- [Profit-Taking Cascade Hypothesis](profit_taking_cascade/README.md): test whether post-rally selling can develop into a larger, measurable reversal.
- [Gold Fair-Value Model](gold_fair_value/README.md): estimate gold's conditional fair value and evaluate deviations from it.
- [AI-Bubble Unwind Scenario](ai_bubble_scenario/README.md): compare asset behavior and portfolio hedges across technology-led drawdown scenarios.
- [Trader Psychology and Crowd Behavior](trader_psychology/README.md): test whether observable sentiment and positioning proxies provide useful information about crowded behavior.
- [Cross-Asset Relationships](cross_asset_relationships/README.md): investigate lead-lag and regime-dependent relationships such as Bitcoin and gold.
- [Market-Regime-Adaptive Strategies](market_regime_strategy/README.md): identify market conditions and test whether strategy selection by regime improves robust performance.

## Research platform

Use [QuantConnect](https://www.quantconnect.com/) and its open-source [LEAN engine](https://github.com/QuantConnect/Lean) as the shared research and backtesting platform rather than maintaining a custom toolkit. LEAN supports Python research notebooks and multi-asset backtests; the CLI can run projects locally using Docker. Python and Docker are prerequisites. The LEAN CLI version is pinned in `requirements.txt` and kept in a repository-local virtual environment.

On Windows, set up the local tools from PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\lean.exe --version
```

Start Docker Desktop before running local LEAN backtests or research; the Docker engine must be running.

Keep each hypothesis, assumptions, and experiment plan in its own folder. Treat results as research rather than investment advice: use point-in-time data, out-of-sample evaluation, and realistic transaction costs before interpreting any apparent edge. Downloaded data and generated backtest outputs are excluded from version control; source code and research notes belong in Git.
