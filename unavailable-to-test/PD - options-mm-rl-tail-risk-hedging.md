# PD - options-mm-rl-tail-risk-hedging (2026)

Paper: https://arxiv.org/abs/2611.10956

Prompt: Distributional TD3 options market-maker hedging trained on empirical SPX replay 1996-2017 vs GBM/SABR/hybrid, OOS 2018-2023 CVaR -3.1% vs delta hedge but +7-10% cost in rising markets; single test path, needs OPRA/OptionMetrics, regime-conditional kill criteria. Research only, no automatic trades. Requires paid/proprietary data named above; if unavailable, stop and say so — never fabricate. Include transaction/borrow/financing costs where relevant, test out of sample, state kill criteria before building. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
