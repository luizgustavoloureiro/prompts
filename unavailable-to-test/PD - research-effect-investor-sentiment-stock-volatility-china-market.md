# PD - research-effect-investor-sentiment-stock-volatility-china-market (2023)

Paper: https://doi.org/10.54254/2754-1169/52/20230721

Paper claim (abstract/summary, unproven until replicated): Based on the information processing deviation in Behavioral Finance Theory, this paper, taking China stock market as the research object, discusses the effect of the overall emotional state of Chinese investors affected by information processing deviation on the stock volatility in the composite market of Shanghai and Shenzhen A-shares (SSAS) and the Science and Technology Innovation Board (STIB). Taking the current situation of China stock market into account, this paper selects the monthly comprehensive index of investor sentiment (CICSI_SDR) from March 2013 to March 2023, as well as the monthly stock returns in the composite market of SSAS and STIB. Then the volatility of stock returns is measured by the asymmetric GARCH model, then further combined with the comprehensive index of investor sentiment (CICSI_SDR), the asymmetric GARCH-VAR model is established. The research results found

Prompt: Build and evaluate 'Research on the Effect of Investor Sentiment on the Stock Volatility in China Market —Based on Asymmetric GARCH-VAR Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
