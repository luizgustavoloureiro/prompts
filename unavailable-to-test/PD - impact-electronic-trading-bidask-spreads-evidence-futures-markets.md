# PD - impact-electronic-trading-bidask-spreads-evidence-futures-markets (2004)

Paper: https://doi.org/10.1002/fut.20106

Paper claim (abstract/summary, unproven until replicated): During 1999 and 2000, three major futures exchanges transferred trading in stock index futures from open outcry to electronic markets: the London International Financial Futures and Options Exchange (LIFFE); the Sydney Futures Exchange (SFE); and the Hong Kong Futures Exchange (HKFE). These changes provide unique natural experiments to compare relative bid‐ask spreads of open outcry vs. electronically traded markets. This paper provides evidence of a decrease in bid‐ask spreads following the introduction of electronic trading, after controlling for changes in price volatility and trading volume. This provides support for the proposition that electronic trading can facilitate higher levels of liquidity and lower transaction costs relative to floor traded markets. However, bid‐ask spreads are more sensitive to price volatility in electronically traded markets, suggesting that the performan

Prompt: Build and evaluate 'The impact of electronic trading on bid‐ask spreads: Evidence from futures markets in Hong Kong, London, and Sydney' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
