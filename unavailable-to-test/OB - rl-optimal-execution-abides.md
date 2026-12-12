# OB - rl-optimal-execution-abides (2024)

Paper: https://ideas.repec.org/p/arx/papers/2411.06389.html

Prompt: Train RL execution agent in multi-agent simulator vs TWAP/VWAP/Almgren-Chriss, validate on licensed depth. Sim-to-real impact gap is main risk. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
