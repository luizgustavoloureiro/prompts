# OB - trading-costs-nonu-s-stocks-new-york-stock (2005)

Paper: https://doi.org/10.1111/j.1475-6803.2005.00133.x

Paper claim (abstract/summary, unproven until replicated): We investigate the differences in market microstructure between U.S. and non‐U.S. stocks cross‐listed on the New York Stock Exchange using a sample of 316 pairs of matched stocks. We find that non‐U.S. stocks have wider spreads and larger adverse‐selection costs than U.S. stocks even after controlling for macro‐level institutional differences. Regression analysis shows that spreads and adverse‐selection costs are negatively correlated with institutional ownership and analyst followings. Thus, the higher spreads and adverse‐selection costs for non‐U.S. stocks can be partly explained by the lower institutional ownership and analyst following of non‐U.S. stocks. In addition, we find that although the spreads and adverse‐selection costs for non‐U.S. stocks are significantly higher before the implementation of Regulation Fair Disclosure (FD), the differences become even greater after Regulati

Prompt: Build and evaluate 'TRADING COSTS OF NON‐U.S. STOCKS ON THE NEW YORK STOCK EXCHANGE: THE EFFECT OF INSTITUTIONAL OWNERSHIP, ANALYST FOLLOWING, AND MARKET REGULATION' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha).
