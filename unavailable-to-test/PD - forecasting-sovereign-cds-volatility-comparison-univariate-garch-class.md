# PD - forecasting-sovereign-cds-volatility-comparison-univariate-garch-class (2020)

Paper: https://doi.org/10.3917/vse.209.0027

Paper claim (abstract/summary, unproven until replicated): Initialement ignoré par les investisseurs, le risque de crédit souverain a été réévalué à la hausse depuis les années 2000, ce qui a contribué à éveiller l’intérêt des spéculateurs pour les CDS souverains. Le besoin croissant de modèles de prévision précis nous a amenés à combler le vide dans la littérature en étudiant la prévisibilité de la volatilité des CDS souverains et en utilisant des modèles linéaires et non linéaires de la classe GARCH. Cet article utilise des données de 38 pays dans le monde, allant de janvier 2006 à mars 2017. Les résultats montrent que les marchés des CDS sont soumis à des périodes de regroupement de volatilité, de non-linéarité, d’effets de levier asymétriques et de comportement à longue mémoire. En utilisant 7 critères statistiques hétéroskédastiques et aucun critère hétéroskédastique robuste, les résultats montrent que les modèles partiellement intégrés sur

Prompt: Build and evaluate 'Forecasting sovereign CDS VOLATILITY: A comparison of univariate GARCH-class models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
