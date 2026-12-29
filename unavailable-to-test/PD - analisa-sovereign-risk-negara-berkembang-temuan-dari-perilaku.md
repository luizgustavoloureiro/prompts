# PD - analisa-sovereign-risk-negara-berkembang-temuan-dari-perilaku (2011)

Paper: https://doi.org/10.21098/bemp.v14i1.455

Paper claim (abstract/summary, unproven until replicated): Persepsi pelaku pasar asing terhadap perekonomian domestik dapat diukur melalui sovereign risk. Risiko ini merupakan hasil evaluasi/assestment lembaga rating mengenai probabilitas suatu entitas berdaulat (negara) akan melakukan wanprestasi terhadap kewajiban komersialnya (Beers dan Cavanaugh, 2006). Wanprestasi ini terjadi baik karena ketiadaan kapasitas maupun kesengajaan.Pengukuran persepsi risiko ini telah cukup lama dilakukan melalui rating oleh suatu lembaga pemeringkat. Menjelang akhir abad ke 20, suatu instrumen baru yakni Credit Default Swap (CDS) muncul sebagai suatu alat pengukuran sovereign risk. Sebagai suatu instrumen yang melakukan lindung nilai terhadap kemungkinan default hutang, maka secara alamiah premi dari CDS akan merefleksikan kemampuan membayar. Terkait dengan konteks sovereign, maka kemampuan membayar ini dapat dihubungkan dengan berbagai variabel ekonomi makro do

Prompt: Build and evaluate 'ANALISA SOVEREIGN RISK NEGARA BERKEMBANG: TEMUAN DARI PERILAKU PREMI CREDIT DEFAULT SWAP' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
