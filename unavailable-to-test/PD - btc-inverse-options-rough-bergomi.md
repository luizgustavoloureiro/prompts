# PD - btc-inverse-options-rough-bergomi (2026)

Paper: https://pith.science/paper/2608.27575

Prompt: Needs Deribit inverse-option trade/IV-surface history; no score without licensed options data. If available, test rBergomi calibration stability (H near lower bound is a red flag) and delta-hedged pricing errors vs Black-Scholes/SVI, with option bid-ask, fees, perp funding hedge, coin-vs-USD accounting. OOS by stress regime. Kill if RMSE remains ~23 vol points or hedges lose after spread. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
