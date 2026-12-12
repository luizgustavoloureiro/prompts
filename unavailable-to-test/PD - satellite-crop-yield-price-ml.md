# PD - satellite-crop-yield-price-ml (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5107698

Prompt: Test: satellite GPP autoencoder yield/price forecasts May-Aug vs SARIMA; needs satellite GPP feed. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: corn/soy futures 2-3bp, licence cost; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if early-season price R2 advantage absent in untouched years. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
