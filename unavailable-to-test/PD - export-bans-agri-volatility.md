# PD - export-bans-agri-volatility (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4117628

Prompt: Test: export-ban dataset + option-implied vol for wheat/corn; needs licensed commodity options IV + ban announcements. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: options spread 5-20% premium; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if IV does not rise on ban imposition controlling VIX/inventories. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
