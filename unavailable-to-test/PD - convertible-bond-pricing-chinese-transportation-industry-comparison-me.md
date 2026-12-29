# PD - convertible-bond-pricing-chinese-transportation-industry-comparison-me (2024)

Paper: https://doi.org/10.33093/ijomfa.2024.5.2.13

Paper claim (abstract/summary, unproven until replicated): One bond type that can lower financing costs for the issuer is a convertible bond. Additionally, its characteristic with option value gives investors access to high-yielding, low-drawdown, and superior investment instruments. Exactly, convertible bonds have a strong market appeal to investors. In recent years, the issuance scale of convertible bonds has continued to expand, and its share in the bond market has gradually increased. Fair pricing is essential to maintaining the convertible bond market’s smooth operation. In light of this, the convertible bonds in the transportation sector listed on the Shanghai Stock Exchange are chosen for this article. Following the acquisition of the fundamental data pertaining to convertible bonds, the bonds are fitted into the bond list using the Black-Scholes and Binomial Tree models. The theoretical value is then priced empirically after other pertin

Prompt: Build and evaluate 'Convertible Bond Pricing in Chinese Transportation Industry : A Comparison Methods Between Binomial Tree model and Black-Scholes Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
