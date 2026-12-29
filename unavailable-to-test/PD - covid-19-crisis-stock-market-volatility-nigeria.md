# PD - covid-19-crisis-stock-market-volatility-nigeria (2022)

Paper: https://doi.org/10.21744/irjmis.v9n3.2081

Paper claim (abstract/summary, unproven until replicated): The economic downturns locally and internationally due to the COVID-19 crisis were the main motivation for this study. However, rather than broadly examining economic indices, this paper focused on the reaction of the Nigerian stock market in terms of volatility to the crisis. The specific objectives of the study were to identify differences in market performance due to the COVID crisis, determine volatility persistence and ascertain the leverage effects of the news on stocks on the stock exchange floor. Adopting an ex-post facto research design, monthly time-series All-Share Index data were analyzed using descriptive statistics, GARCH(1,1), and EGARCH models. It was found that volatility existed in the market during the COVID-19 crisis however volatility persistence was low. EGARCH results showed asymmetric parameters did not exist revealing the form of leverage effect COVID-19 posed to

Prompt: Build and evaluate 'COVID-19 crisis and stock market volatility in Nigeria' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
