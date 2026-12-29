# PD - assessing-danantara-s-alignment-santiago-principles-indonesia-s (2026)

Paper: https://doi.org/10.29303/ulrev.v10i1.479

Paper claim (abstract/summary, unproven until replicated): This article examines the alignment of Indonesia’s newly established sovereign wealth fund, Daya Anagata Nusantara (Danantara), with the Santiago Principles on the global best-practice standards for sovereign wealth funds (SWFs). Danantara was created by Law No. 1 of 2025 (Third Amendment to the SOE Law) and subsequently governed under Law No. 16 of 2025 (Fourth Amendment) as a transformative vehicle to manage key state-owned assets, raising questions about its governance, transparency, and adherence to international norms. This study situates Danantara’s legal and institutional framework against the Santiago Principles’ guidelines, analyzing convergences, gaps, and challenges. It first clarifies the Santiago Principles’ content, legal status as soft law, and persuasive force in guiding SWF behavior globally. It then details Indonesia’s SWF architecture post-2025, highlighting Danantara’

Prompt: Build and evaluate 'Assessing DANANTARA's Alignment with the Santiago Principles: Indonesia's Sovereign Wealth Fund Legal Regime in Comparative Perspective' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
