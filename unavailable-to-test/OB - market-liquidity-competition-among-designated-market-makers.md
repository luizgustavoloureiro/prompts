# OB - market-liquidity-competition-among-designated-market-makers (2024)

Paper: https://doi.org/10.1287/mnsc.2022.01801

Paper claim (abstract/summary, unproven until replicated): Do competition and incentives offered to designated market makers (DMMs) improve market liquidity? We employ data from NYSE Euronext Paris to show that exogenous changes in contract design lead to significant decreases in quoted and effective spreads. In particular, market liquidity increases the most for stocks with the largest increase in competition among DMMs. Our analysis shows that competition among DMMs is an important aspect of contract design, along with elements such as rebates and requirements. This paper was accepted by Kay Giesecke, finance. Funding: M. G. Subrahmanyam thanks the Alexander von Humboldt Foundation for generous financial support via the Anneliese Maier Award. L. Pelizzon thanks the Leibniz Institute for Financial Research SAFE for financially sponsoring this research and Italian Ministry for University and Research [MIUR–2017RSMPZZ]. This work was also support

Prompt: Build and evaluate 'Market Liquidity and Competition Among Designated Market Makers' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
