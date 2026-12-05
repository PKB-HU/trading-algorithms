# Trader Psychology and Crowd Behavior

## Research idea

Test whether observable proxies for crowd positioning or sentiment help describe subsequent market behavior. The starting intuition is that crowded consensus, panic, or rapid shifts in attention may be associated with elevated volatility, continuation, or reversal. Market prices alone do not reveal what individual traders believe, so the project must avoid treating a proxy as a direct measurement of psychology.

## Questions to test

- Which public, timestamped measures can serve as defensible sentiment or positioning proxies?
- Do extreme readings add predictive value beyond returns, volatility, and market regime?
- Is the effect continuation, reversal, or merely higher uncertainty?
- Does the relationship survive changes in proxy, asset, sample period, and transaction costs?

## First experiment

Select one asset class and one or two data sources with documented coverage and release timing. Candidate inputs might include surveys, exchange positioning reports, options-implied measures, fund flows, or carefully documented attention indicators. Record the publication timestamp and the earliest time a strategy could have acted on each value.

Define "extreme" using a trailing distribution computed only from past observations. Compare forward return distributions and volatility after extreme versus ordinary readings, with controls for trend, volatility, and broad market conditions. Use a chronological holdout, predefine horizons and comparisons, and report effect sizes with uncertainty rather than only statistical significance.

## Limits

Sentiment datasets can be sparse, revised, biased toward particular participants, or changed by methodology. Trying many thresholds and horizons can create spurious discoveries. A proxy should be described as a proxy, not as proof of what "the majority" thinks or intends.
