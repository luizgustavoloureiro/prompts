# OB - price-formation-seller-satisfaction-degree-competition-colombo-tea (2018)

Paper: https://doi.org/10.4038/aeb.v2i1.66

Paper claim (abstract/summary, unproven until replicated): Colombo Tea Auction is the main marketing channel to dispose bulk tea in Sri Lanka. This study was carried out to assess the price formation, market concentration, degree of competition among buyers and to examine the sellers’ satisfaction at the Colombo Tea Auction. Primary data were collected from tea producers (sellers), brokers and officers of Sri Lanka Tea Board (SLTB). Secondary data were collected from Colombo Brokers Association, SLTB and selected brokering companies. Tea price formation factors, market share and competitiveness of buyers at the auction were analysed using Multiple Linear Regression, four firm Concentration Ratio (CR4) and Herfindahal-Hirshman Index (HHI) respectively. The results revealed that, tea grade, elevation, previous auction price, valuation price and net quantity of the tea lot affected 93.9% for the price formation. Results further revealed that CR4 an

Prompt: Build and evaluate 'Price Formation, Seller Satisfaction and Degree of Competition in the Colombo Tea Auction' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
