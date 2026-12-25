# PD - esg-rating-disclosure-stock-price-crash-risk-evidence (2025)

Paper: https://doi.org/10.54254/2754-1169/2024.26699

Paper claim (abstract/summary, unproven until replicated): This study analyzes how the disclosure of ESG ratings influences the possibility of stock price crashes in the Chinese stock market, by employing a quantitative research methodology, utilizing a large sample of data on ESG ratings, stock prices, and other relevant financial metrics of Chinese companies for the period 2009-2022 from the CRSP and Hexun website. The results reveal that higher ESG ratings are linked to lower information asymmetry between firms and the market, leading to a reduced risk of stock price crashes. Through regression analyses, it is worth noting that while ESG scores generally correlate with decreased crash risk, the impact varies across different sectors, with traditional industries showing less sensitivity to ESG ratings. This suggests a critical need for enhanced promotion and enforcement of ESG practices within the Chinese market. Overall, this research contrib

Prompt: Build and evaluate 'ESG Rating Disclosure and Stock Price Crash Risk: Evidence from the Chinese Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
