# PD - bond-issuer-default-graph-pretraining (2025)

Paper: https://arxiv.org/html/2501.03268v1

Prompt: Test whether heterogeneous graph masked-autoencoder pretraining improves issuer default propagation prediction. Data/universe: enterprise knowledge graph licensed/private; point-in-time, no look-ahead, pre-register signal and rebalance. Costs: avoidance, spread; report gross vs net, turnover, drawdown and capacity. Walk-forward out-of-sample (expanding window, untouched final holdout) vs duration/rating-matched benchmark. Kill criteria first: stop if no gain over GAT/GraphSAGE on held-out issuers. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
