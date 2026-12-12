# PD - predicting-oil-market-text (2023)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3944427

Prompt: Test: text-based energy news variables vs traditional predictors for oil spot/futures/vol; needs licensed news archive. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: CL 1-2bp, news licence; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if text variables add no OOS value in two-variable models. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
