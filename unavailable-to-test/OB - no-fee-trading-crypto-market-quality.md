# OB - no-fee-trading-crypto-market-quality

Paper: https://cris.unibo.it/retrieve/ae1c7f77-aec4-4fa0-9733-60753ce00768/Galati2024_JBF.pdf

Prompt: Test Binance zero maker-taker fee effects on spreads, depth and total customer transaction costs; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
