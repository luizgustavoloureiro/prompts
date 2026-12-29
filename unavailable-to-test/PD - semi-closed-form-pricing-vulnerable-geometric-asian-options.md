# PD - semi-closed-form-pricing-vulnerable-geometric-asian-options (2026)

Paper: https://doi.org/10.3390/math14152673

Paper claim (abstract/summary, unproven until replicated): This paper develops a semi-closed-form pricing framework for vulnerable geometric Asian options under a three-factor stochastic volatility jump-diffusion model with stochastic interest rates. To the best of our knowledge, this is the new framework to simultaneously accommodate common and idiosyncratic volatility, co-jumps, stochastic rates, and counterparty default risk in a 2D-FFT setting. The theoretical contribution is threefold: (i) a fully flexible correlation structure among asset returns, volatility factors, and the short rate; (ii) a default intensity jump component correlated with asset jumps; and (iii) a two-dimensional fast Fourier transform (2D-FFT) algorithm that computes prices and all Greeks in a single execution. Numerical results demonstrate speedup factors of 22.6 to 114.2 over Monte Carlo simulation at comparable accuracy (APE below 0.02%), with near-constant time scal

Prompt: Build and evaluate 'Semi-Closed-Form Pricing of Vulnerable Geometric Asian Options Under a Three-Factor Stochastic Volatility Jump-Diffusion Model with Stochastic Interest Rates' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
