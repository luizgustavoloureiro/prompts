# PD - gnn-news-sentiment-bloomberg (2025)

Paper: https://arxiv.org/abs/2512.08567v1

Prompt: Bloomberg news is the proprietary input, so no licensed feed means no test. Skeptical target: 53% direction accuracy must survive removing same-day articles published after the close and beat a no-graph LSTM on identical articles. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
