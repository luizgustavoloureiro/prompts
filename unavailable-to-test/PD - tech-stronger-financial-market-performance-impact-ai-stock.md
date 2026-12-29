# PD - tech-stronger-financial-market-performance-impact-ai-stock (2024)

Paper: https://doi.org/10.1108/ijoem-10-2023-1717

Paper claim (abstract/summary, unproven until replicated): Purpose The increasing awareness and adoption of technology, particularly artificial intelligence (AI), reshapes industries and daily life, fostering a proactive approach to risk management and leveraging advanced analytics, which may affect the stock price crash risk (SPCR). The main objective of the current study is to explore how AI adoption influences SPCR. Design/methodology/approach This study employs an Ordinary Least Squares (OLS) fixed-effect regression model to explore the impact of AI on SPCR in Chinese A-share listed companies from 2010 to 2020. Further, number of robustness analysis (2SLS, PSM and Sys-GMM) and channel analysis are used to validate the findings. Findings The primary findings emphasize that AI adoption significantly reduces SPCR likelihood. Further, channel analysis indicates that AI adoption enhances internal control quality, contributing to a reduction in fi

Prompt: Build and evaluate 'Tech for stronger financial market performance: the impact of AI on stock price crash risk in emerging market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
