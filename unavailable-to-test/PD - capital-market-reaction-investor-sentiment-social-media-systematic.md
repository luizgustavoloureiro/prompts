# PD - capital-market-reaction-investor-sentiment-social-media-systematic (2025)

Paper: https://doi.org/10.61990/ijamesc.v3i6.644

Paper claim (abstract/summary, unproven until replicated): This study aims to systematically examine the relationship between investor sentiment on social media and capital market reactions in the context of modern finance. The approach used is Systematic Literature Review (SLR) with reference to the PRISMA guidelines, in order to identify, evaluate, and synthesize the results of previous research that are relevant and indexed in reputable journals. Analysis was carried out on publication trends, geographical context, sentiment analysis methods, and empirical results related to the influence of sentiment on stock prices, volatility, and other market variables. The results of the study show that investor sentiment on social media plays a significant role in influencing the dynamics of the capital market. Information spread through digital platforms such as Twitter, Reddit, and Weibo are able to shape the collective perception of investors which h

Prompt: Build and evaluate 'CAPITAL MARKET REACTION TO INVESTOR SENTIMENT ON SOCIAL MEDIA: SYSTEMATIC LITERATURE REVIEW' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
