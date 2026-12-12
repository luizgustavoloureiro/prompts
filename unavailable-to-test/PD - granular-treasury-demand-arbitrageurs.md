# PD - granular-treasury-demand-arbitrageurs (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4940397

Prompt: Test whether cross-maturity substitution makes tightening raise term premia. Data/universe: sector-level Treasury holdings (TIC/Flow of Funds granular), yields; point-in-time, no look-ahead, pre-register signal and rebalance. Costs: futures hedge 1-2bp, cash Treasury 1-3bp; report gross vs net, turnover, drawdown and capacity. Walk-forward out-of-sample (expanding window, untouched final holdout) vs duration/rating-matched benchmark. Kill criteria first: stop if demand elasticity sign/maturity slope not replicated. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
