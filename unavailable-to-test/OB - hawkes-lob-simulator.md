# OB - hawkes-lob-simulator (2025)

Paper: https://thequant.space/flowcharts/a-deterministic-limit-order-book-simulator-with-hawkes-drive/

Prompt: Build a deterministic limit-order-book simulator driven by multivariate marked Hawkes order flow, with time-rescaling diagnostics and calibration checks. Paper referenced there: arXiv 2510.08085. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
