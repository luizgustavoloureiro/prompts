# OB - international-stock-market-liquidity-review (2016)

Paper: https://doi.org/10.1108/mf-04-2015-0096

Paper claim (abstract/summary, unproven until replicated): Purpose – The purpose of this paper is to review the literature on liquidity in international stock markets, highlights differences and similarities in empirical results across existing studies, and identifies areas requiring further research. Design/methodology/approach – International cross-country studies on stock market liquidity are categorized and reviewed. Important relevant single-country studies are also discussed. Findings – Market liquidity is influenced by exchange characteristics (e.g. the presence of market makers) and regulations (e.g. short-sales constraints). The literature has identified the most appropriate liquidity measures for global research, and for emerging and frontier markets, respectively. Major empirical facts are as follows. Liquidity co-varies within and across countries. Both the liquidity level and liquidity uncertainty are priced internationally. Liquidi

Prompt: Build and evaluate 'International stock market liquidity: a review' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
