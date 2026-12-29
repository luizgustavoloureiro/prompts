# PD - tipologi-tafsir-ekonomi-terhadap-cryptocurrency-berbasis-stabilitas-ni (2026)

Paper: https://doi.org/10.47467/alkharaj.v8i9.13024

Paper claim (abstract/summary, unproven until replicated): The rise of cryptocurrency raises a fundamental issue in Islamic economics: can decentralized digital assets perform the functions of money (naqd) and a medium of exchange (tsaman) as required by Islamic law? Most previous studies treat cryptocurrency as a single, uniform category, thus failing to capture the fundamental differences between highly volatile assets such as Bitcoin and highly stable assets such as stablecoins. This study aims to develop a typology of economic interpretations of cryptocurrency based on the level of value stability to test its suitability as a medium of exchange within the framework of Islamic law (maqashid), specifically hifdz al-mal. The study uses a library research method with a qualitative-comparative approach that integrates maqashid (money), maudhu'i (thematic) interpretations, and contemporary contextual interpretations of Q.S. An-Nisa [4]: ​​29 and Q

Prompt: Build and evaluate 'Tipologi Tafsir Ekonomi terhadap Cryptocurrency Berbasis Stabilitas Nilai: Komparasi Bitcoin dan Stablecoin sebagai Alat Tukar dalam Kerangka Maqashid Syariah (Hifdz al-Mal)' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
