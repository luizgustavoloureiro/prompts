# PD - uniswap-slippage-mev-cost-decomposition (2023)

Paper: https://arxiv.org/abs/2309.13648

Prompt: Needs the authors' Uniswap interface quote history and mempool visibility to split benign from adversarial slippage; without that licensed/archived quote data, stop rather than proxying quotes from pool state after the fact. If data is obtained, check whether reordering slippage survives excluding PEPE mania blocks. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
