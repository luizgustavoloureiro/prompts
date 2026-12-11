# OB - closing-auction-volume-reversal (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4757345.

Prompt: Build a closing-auction research signal flagging large auction share/imbalance days and test overnight reversal of the closing-auction return. Skeptical replication: Paper reports ~14% systematic reversal in Europe; verify executable overnight costs. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
