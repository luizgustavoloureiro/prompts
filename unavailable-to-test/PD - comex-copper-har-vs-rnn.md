# PD - comex-copper-har-vs-rnn (2024)

Paper: https://arxiv.org/abs/2409.08356v1

Prompt: Replicate HAR vs GARCH/RNN/LSTM/GRU for COMEX copper RV at daily and hourly sampling; needs licensed intraday futures data, so stop if only daily closes exist. Kill if HAR's QLIKE edge vanishes under Diebold-Mariano/MCS or if hourly DL gains are just sampling-frequency artefacts. Research only, no trades. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
