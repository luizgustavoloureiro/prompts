# PD - study-hedging-safe-haven-features-non-fungible-tokens (2024)

Paper: https://doi.org/10.1177/09726527241257359

Paper claim (abstract/summary, unproven until replicated): This study examines the hedging and safe-haven characteristics across the various segments of non-fungible tokens (NFTs). It adopts the case study approach to blend the key study findings on the risk and return aspects of different NFT segments. The study finds that various segments of NFTs have mixed levels of correlations with traditional financial assets. Online games and metaverse segments of NFTs display a link to the crypto assets. Similarly, only the metaverse segment shows an association with the market sentiment. Art, online games, and collectibles segments within the NFTs space show mixed levels of hedging. However, all NFT segments under consideration show ambiguous safe-haven facets. Overall, the present study highlights some of the important aspects to consider while investing in the different segments of NFTs with respect to portfolio optimization, market dynamics, and risk

Prompt: Build and evaluate 'A Study on the Hedging and Safe-Haven Features of Non-fungible Tokens Segments' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
