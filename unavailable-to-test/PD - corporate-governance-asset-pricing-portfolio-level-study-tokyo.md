# PD - corporate-governance-asset-pricing-portfolio-level-study-tokyo (2026)

Paper: https://doi.org/10.3390/risks14070171

Paper claim (abstract/summary, unproven until replicated): This study examines whether corporate governance helps explain cross-sectional stock return variation on the Tokyo Stock Exchange. We construct 32 portfolios sorted by firm size, book-to-market equity, profitability, investment, and a governance indicator distinguishing institutional and participatory structures. Using monthly data from 2010–2017, we estimate Fama–French five-, six-, and seven-factor models with ARIMAX specifications to address serial correlation. Unlike most existing Japan-focused studies that examine corporate governance primarily through firm-level regressions or simple portfolio sorts without incorporating it as a risk factor, this study adopts a more comprehensive approach by constructing governance-sorted portfolios and including a governance-mimicking factor (IMP) as an additional risk factor within multi-factor asset pricing models. We find governance has strong 

Prompt: Build and evaluate 'Corporate Governance and Asset Pricing: A Portfolio-Level Study of the Tokyo Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
