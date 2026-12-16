# OB - passive-action-residual-flow-lob-simulation (2026)

Paper: https://arxiv.org/abs/2612.19711
Title: Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation
Focus: Microstructure / LOB simulation
Key finding (abstract): 128 contexts: normalised new-action MAE 0.4707, drift 0.3236 joint model; reduces pre-adaptation error 10.7-13.7% in ABIDES-style setting (abstract, via listing). Simulator, not alpha.

Prompt: Research only, no trades, $0 spend. Show the RESULT of applying this strategy, not just code. Luiz already has data access — do not pad with data-fetching instructions; use stored price history in personal-investment-intelligence where testable.

## Exact rules
UNAVAILABLE: needs licensed order-book/message data. Reference licensed Reuters/LSEG depth via LSEG Real-Time SDK https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement). Never simulate depth and present as Reuters/LSEG. If entitled: freeze passive generator, adapt action residual to new order sizes, validate fill/impact vs held-out book days.
Flag any rule the paper leaves ambiguous and the choice made. No look-ahead in features, universe, corporate actions, timestamps or hyperparameters.

## Deterministic backtest
Fixed seed(s), next-bar fills, point-in-time universe, unit tests for signal timing/costs/position accounting. Same inputs must reproduce identical numbers; report seed dispersion for any ML/RL model.

## Results table (required)
Total return, CAGR, Sharpe, Sortino, max drawdown, win rate, turnover, number of trades, average exposure, benchmark return/Sharpe, and gross vs net of fees/spread/slippage/financing-borrow. Include cost-doubling sensitivity.

## Validation
In-sample vs out-of-sample and walk-forward splits stated before running; parameter sensitivity across every range above; regime/subperiod breakdown (bull/bear/high-vol, crisis windows in sample); multiple-testing note if many variants tried.

## Outputs
Equity curve and drawdown series (data + chart) for strategy vs benchmark; exposure and turnover over time.

## Verdict and kill criteria
Compare net OOS result with the paper's claimed result above and explain the gap (costs, sample, universe, look-ahead, selection/multiple testing). Kill criteria stated before running: abandon if net OOS Sharpe <= benchmark, edge exists only gross/in-sample/at one parameter/one seed, drawdown not improved at matched exposure, or turnover costs eat the gain. Claims unproven until replicated after costs.
