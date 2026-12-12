# PD - mmf-tbill-repo-market-power (2023)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4341230

Prompt: Test whether MMF allocation internalises T-bill price impact, tilts to Fed repo when liquidity low. Data/universe: granular MMF holdings, T-bill/repo rates; point-in-time, no look-ahead, pre-register signal and rebalance. Costs: bill spread 1-3bp; report gross vs net, turnover, drawdown and capacity. Walk-forward out-of-sample (expanding window, untouched final holdout) vs duration/rating-matched benchmark. Kill criteria first: stop if allocation does not move bill liquidity premium. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
