# PD - agri-price-volatility-climate-scenarios (2025)

Paper: https://arxiv.org/html/2503.24324v1

Prompt: Test: EGARCH weather-volatility for Indian soybean/rice/cotton; needs ERA5 + local mandi/MSP data as in paper. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: illiquid local basis, no assumed futures access; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if weather does not improve vol forecast vs EGARCH alone. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
