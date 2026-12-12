# PD - global-currency-hedging-ambiguity (2024)

Paper: https://www.sciencedirect.com/science/article/pii/S0378426624002802

Prompt: Test: ambiguity-averse ridge-regression currency exposure; needs licensed global equity/bond + FX forward panel as in paper. Point-in-time only, pre-register signal/rebalance, no look-ahead. Costs: forward 1-5bp, estimation-error haircut; report gross vs net, turnover, drawdown, capacity. Walk-forward out-of-sample with untouched final holdout vs matched benchmark (random walk / static hedge / no-change as appropriate). Kill criteria first: stop if ambiguity term does not raise hedge ratios or cut OOS variance. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
