# PD - china-bond-default-multimodal-emdlot (2025)

Paper: https://arxiv.org/html/2509.10802v1

Prompt: Test whether multimodal time-aware LSTM on financials+prospectuses beats XGBoost for China bond default classes. Data/universe: China firm financials/prospectuses licensed; point-in-time, no look-ahead, pre-register signal and rebalance. Costs: avoidance only; bond spread/illiquidity; report gross vs net, turnover, drawdown and capacity. Walk-forward out-of-sample (expanding window, untouched final holdout) vs duration/rating-matched benchmark. Kill criteria first: stop if recall/F1 not above XGBoost on post-2022 defaults. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
