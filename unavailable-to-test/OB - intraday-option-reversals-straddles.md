# OB - intraday-option-reversals-straddles (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5081696

Prompt: Build a half-hour zero-delta straddle reversal test with demand proxies (IV changes, spreads, volume) and inventory-pricing interpretation. Skepticism: reversals robust to stated costs often die at real NBBO crossing in size; require licensed intraday book depth via LSEG Real-Time SDK, queue/latency modelling, and stop if entitlement unavailable. Never fabricate depth. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
