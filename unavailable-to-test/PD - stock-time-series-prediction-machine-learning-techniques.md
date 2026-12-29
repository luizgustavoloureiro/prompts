# PD - stock-time-series-prediction-machine-learning-techniques (2023)

Paper: https://doi.org/10.22214/ijraset.2023.50643

Paper claim (abstract/summary, unproven until replicated): Stock is a place where buying and selling of shares be for intimately listed companies and stock exchange is the middleman that allows buying and selling of shares. Stock request vaticination is a grueling task due to the largely noisy, complex and chaotic nature of the stock price data. The intraday patterns are linked using the point engineering schemes and several machine literacy techniques. The deep literacy styles are combined with rearmost machine literacy models to rognosticate the direction of the ending price. Accuracy plays an important part in stock request vaticination. Although numerous algorithms are available for this purpose, opting the most accurate one continues to be the abecedarian task in getting the stylish results. In order to achieve this we're combining different models and creating a hybrid model( LSTM with GRU) which provides better accuracy.

Prompt: Build and evaluate 'Stock Time Series Prediction Using Machine Learning Techniques' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
