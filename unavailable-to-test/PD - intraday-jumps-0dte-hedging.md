# PD - intraday-jumps-0dte-hedging (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5223127

Prompt: Build a 0DTE SPXW research decomposition of premia into diffusion/vol/jump components and hedge only the jump component intraday. Skeptical replication: Jump premium claimed nearly twice diffusion+vol; sensitive to model/quote filtering. Research only, no automatic trades. Needs the paid/licensed/proprietary data named in the paper; if unavailable, stop and say so — never fabricate it. Guard look-ahead with point-in-time timestamps, include costs/borrow/liquidity limits, test out of sample, state kill criteria first.
