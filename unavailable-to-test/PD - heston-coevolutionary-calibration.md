# PD - heston-coevolutionary-calibration (2025)

Paper: https://arxiv.org/html/2512.03922

Prompt: Build a co-evolutionary Heston calibrator (GA plus evolving neural inverse map) and audit its train-validation gap vs Latin-hypercube training. Skepticism: paper itself shows co-evolution overfits the target surface; adopt only if OOS surface stability beats LHS at equal compute. Needs paid option surfaces for market tests; synthetic first. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
