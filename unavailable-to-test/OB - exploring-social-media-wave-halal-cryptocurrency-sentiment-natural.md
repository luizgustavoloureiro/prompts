# OB - exploring-social-media-wave-halal-cryptocurrency-sentiment-natural (2026)

Paper: https://doi.org/10.22515/shirkah.v11i2.1022

Paper claim (abstract/summary, unproven until replicated): Cryptocurrency's popularity is primarily driven by user trends and Central Bank Digital Currency initiatives. However, specific Islamic communities identified vary in comprehension of halal and haram due to level and Shariah compliance discrepancies. This study seeks to understand the Muslim community’s perspective on halal cryptocurrency on X, Instagram, Facebook, TikTok, and YouTube. This study has gathered and studied 11,059 comments based on a Natural Language Processing (NLP) approach. This study also uses data triangulation, achieved by intercoder agreement and with a series of complementary studies: word clouds, tree maps, Sankey diagrams, and sentiment layers using the ATLAS software. The results demonstrated that, on social media, issues and terms related to crypto have a high frequency of pronunciation and interpretation. Based on sentiment analysis, 76.92% of comments expresse

Prompt: Build and evaluate 'Exploring the Social Media Wave of Halal Cryptocurrency Sentiment: A Natural Language Processing Approach' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
