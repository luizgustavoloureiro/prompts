# PD - tradingagents-multi-llm (2024)

Paper: https://arxiv.org/abs/2412.20138?context=cs

Prompt: Implement role-specialized LLM trading agents over licensed feeds with point-in-time cutoffs and full costs. Skeptical: claimed Sharpe 5.6-8.2 over <3 months, 3 tickers. Research only, no automatic trades. Needs the paid/licensed/proprietary data named in the paper; if unavailable, stop and say so — never fabricate it. Guard look-ahead with point-in-time timestamps, include costs/liquidity/borrow limits, test out of sample, state kill criteria first.
