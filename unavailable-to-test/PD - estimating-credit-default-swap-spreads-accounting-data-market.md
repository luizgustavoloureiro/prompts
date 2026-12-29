# PD - estimating-credit-default-swap-spreads-accounting-data-market (2015)

Paper: https://doi.org/10.3280/fr2014-002003

Paper claim (abstract/summary, unproven until replicated): The aim of this paper is to define a model for estimating the theoretical Credit Default Swap spread of European banks considering firms' accounting data, market quotes, official ratings and macroeconomic variables. We detect a significant log-linear relation between Credit Default Swaps spreads and four explanatory variables determined on the basis of the stock price, the financial structure, the equity composition, the incidence of the reserve for loan losses on total loans, the official ratings and macroeconomic indicators of the country of domicile of each company. The empirical results show that for the period from 2008 to 2013 the model has a high statistical significance and a remarkable explanatory power. Our main contribution to the existing literature is the exploration of new determinants of banks' credit risk and the provision of new evidence on the determinants of banks' def

Prompt: Build and evaluate 'Estimating credit default swap spreads using accounting data, market quotes and credit ratings: the European Banks Case' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
