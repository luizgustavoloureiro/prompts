# PD - impact-liquidity-risk-corporate-bond-pricing-china (2024)

Paper: https://doi.org/10.54254/2754-1169/79/20241779

Paper claim (abstract/summary, unproven until replicated): This paper investigates the impact of liquidity risk on bond pricing in the bond market after the end of COVID-19. The paper hypothesizes a significant impact of liquidity risk on bond pricing in the bond market and introduces several variables such as liquidity ratio, coupon rate, issuance cycle, return on equity (ROE), and issuance volume for testing. The paper analyses and compares the impact of liquidity risk on corporate bond pricing through least squares (OLS) regression analysis (data from the iFinD database). The study shows that the liquidity risk of bonds has a significant impact on the market interest rate of corporate bonds, which directly proves that the impact of liquidity risk on corporate bond pricing in the bond market is highly significant. This paper reveals that liquidity risk is crucial to bond pricing in the bond market that liquidity risk is a key factor in determi

Prompt: Build and evaluate 'The Impact of Liquidity Risk on Corporate Bond Pricing in China' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
