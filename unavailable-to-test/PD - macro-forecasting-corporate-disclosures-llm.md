# PD - macro-forecasting-corporate-disclosures-llm (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5594411

Prompt: Test: 31-topic disclosure tone from 890k filings forecasting GDP/consumption; needs licensed filing text processing at scale. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: allocation 2-5bp, data/compute cost; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if disclosures do not beat FRED-MD at long horizons OOS. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
