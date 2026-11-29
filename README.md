# Trading Algorithms

Research projects and systematic trading experiments.

- [Profit-Taking Cascade Hypothesis](profit_taking_cascade/README.md): project overview and research plan.

## Recommended Platform: QuantConnect

Use [QuantConnect](https://www.quantconnect.com/) and its open-source [LEAN engine](https://github.com/QuantConnect/Lean) instead of maintaining a custom shared toolkit. It combines Python research notebooks, historical market and alternative data, multi-asset backtesting, optimization, and visual results in a browser UI. The same LEAN engine can also run locally through its CLI.

LEAN has about 22.8k GitHub stars, and QuantConnect reports a community of 571k. These are platform-reported, changing figures; the main reason for choosing it here is that the research, backtesting, data, and visible results fit together in one mature workflow.

### Start

1. Create an account at [QuantConnect](https://www.quantconnect.com/).
2. Create a Python project and use the Research notebook to inspect price history, build event definitions, and chart candidate signals.
3. Move the frozen signal rules into a LEAN algorithm and run a historical backtest. Inspect the equity curve, trades, drawdowns, and summary statistics in the results view.
4. Check [pricing and dataset access](https://www.quantconnect.com/pricing/) before relying on specific cloud resources or alternative data; availability and costs vary.

For the profit-taking-cascade study, keep event features based only on information available at signal time, use explicit execution assumptions and costs, and retain a chronological out-of-sample period. A backtest is a research simulation, not evidence that a strategy will work live.
