# PD - option-greeks-jump-crash-prediction — Predicting Stock Jumps and Crashes Using Options (2025)

Paper: https://onlinelibrary.wiley.com/doi/10.1002/fut.22609

Prompt: Build a LightGBM long-short using option IV/Greeks (especially puts) to forecast extreme returns, requiring licensed US options history and strict point-in-time alignment. Research only, no automatic trades. Needs the paid/licensed/proprietary data named in the paper; if unavailable, stop and say so — never fabricate it. Guard look-ahead with point-in-time timestamps, include costs/liquidity limits, test out of sample, state kill criteria first.
