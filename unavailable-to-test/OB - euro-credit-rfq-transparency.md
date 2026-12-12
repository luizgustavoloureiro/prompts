# OB - euro-credit-rfq-transparency (2024)

Paper: https://papers.ssrn.com/abstract=4839265

Prompt: Build: Model principal-vs-agency RFQ choice in European corporate bonds; predict transaction cost by trade size and bond age under transparency shocks. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: Proprietary European transaction database; may not transfer to TRACE/US.
