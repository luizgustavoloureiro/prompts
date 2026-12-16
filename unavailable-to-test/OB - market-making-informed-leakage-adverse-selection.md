# OB - market-making-informed-leakage-adverse-selection (2026)

Paper: https://arxiv.org/abs/2612.18365v1
Title: Market Making and Informed Trading: Leakage of Information and Adverse Selection
Focus: High-frequency / market microstructure (order book)
Key finding (abstract): Monopolist market maker: inventory-skewed quotes mitigate adverse selection without signal; using signal leaks it and can raise adverse-selection cost above benefit (abstract).

Prompt: Research only, no trades, $0 spend. Show the RESULT of applying this strategy/audit, not just code. Luiz already has data access — do not pad with data-fetching instructions; use stored price history in personal-investment-intelligence where testable.

## Exact rules
Requires licensed Reuters/LSEG depth via LSEG Real-Time SDK https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement). If entitled: quote skew vs inventory, signal on/off, measure markouts/adverse selection at 1s/10s/60s, fill rates, PnL net fees; parameters skew, spread, inventory cap. Never simulate depth as LSEG data; no score.
Flag any rule the paper leaves ambiguous and the choice made. No look-ahead in features, universe, corporate actions, timestamps or hyperparameters.

## Deterministic backtest
Fixed seed, next-bar fills, point-in-time universe, unit tests for signal timing/costs/position accounting. Same inputs must reproduce identical numbers.

## Results table (required)
Total return, CAGR, Sharpe, Sortino, max drawdown, win rate, turnover, number of trades, average exposure, benchmark return/Sharpe, and gross vs net of fees/spread/slippage/financing-borrow. Include cost-doubling sensitivity.

## Validation
In-sample vs out-of-sample and walk-forward splits stated before running; parameter sensitivity across every range above; regime/subperiod breakdown (bull/bear/high-vol, crisis windows in sample); multiple-testing note if many variants tried.

## Outputs
Equity curve and drawdown series (data + chart) for strategy vs benchmark; exposure and turnover over time.

## Verdict and kill criteria
Compare net OOS result with the paper's claimed result above and explain the gap (costs, sample, universe, look-ahead, selection/multiple testing). Kill criteria stated before running: abandon if net OOS Sharpe <= benchmark, edge exists only gross/in-sample/at one parameter, drawdown not improved at matched exposure, or turnover costs eat the gain. Claims unproven until replicated after costs.
