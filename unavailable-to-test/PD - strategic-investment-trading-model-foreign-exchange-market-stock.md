# PD - strategic-investment-trading-model-foreign-exchange-market-stock (2023)

Paper: https://doi.org/10.52783/rlj.v11i10s.1719

Paper claim (abstract/summary, unproven until replicated): The project aims to propose a strategic trading model to invest in the stock market of currencies and indices, so that the model generates profitability for investors. The model is composed of an intraday trading strategy designed based on stock market indicators, these being moving averages, parabolic sar, volume, zigzag indicator that determines the maximum and minimum prices of certain financial instruments. In addition to strategy the model consists of technical and fundamental analysis, risk management, decision making and trading plan. The financial instruments in which the results have been verified after applying the strategy for 12 months with a total of 500 results, 254 in indices and 246 in currencies are the parities EURUSD (Euro / US Dollar), GBPUSD (British Pound / US Dollar) and EURGBP (Euro / British Pound ) as currency instruments, while as index instruments it has been 

Prompt: Build and evaluate 'STRATEGIC INVESTMENT TRADING MODEL FOREIGN EXCHANGE MARKET, STOCK INDICES, USING STATISTICAL SOFTWARE, COMPANY INVERQUITO SOCIEDAD AN ORNIMA IN THE ECUADORIAN SECURITIES MARKET LAW' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
