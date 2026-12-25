# PD - transforming-indian-stock-market-role-artificial-intelligence-trading (2025)

Paper: https://doi.org/10.1177/09702385251355066

Paper claim (abstract/summary, unproven until replicated): This study explores the integration of artificial intelligence (AI) in the Indian stock market, focusing on its impact on equity trading and investment decisions. The research adopts a mixed-methods approach, utilising surveys and interviews to analyse traders’ profiles, social media influence and the effectiveness of AI-driven tools. Findings reveal that most traders are young investors allocating less than 25% of their portfolios to equities. Social media platforms, particularly Telegram and Instagram, play a significant role in shaping investment decisions, with stock analysis and recommendations being the most consumed content. AI tools, such as stock screeners and financial news aggregators, have moderately improved decision-making efficiency, though concerns regarding their reliability persist. The study underscores the need for enhanced educational initiatives for traders, improve

Prompt: Build and evaluate 'Transforming the Indian Stock Market: The Role of Artificial Intelligence in Trading and Decision-making' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
