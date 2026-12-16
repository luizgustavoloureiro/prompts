# PD - iv-surface-earnings-distribution-shift (2026)

Paper: https://arxiv.org/abs/2612.21344
Title: Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days
Focus: Options / volatility
Key finding (abstract): 1,395 earnings transitions, 63 names, 319-underlying corpus; ordinary-day models degrade 6.0-7.9x on earnings days; Event-LoRA 22% under linear regression on past earnings, 42x fewer trainable weights than full FT (abstract, via listing).

Prompt: Research only, no trades, $0 spend. Show the RESULT of applying this strategy, not just code. Luiz already has data access — do not pad with data-fetching instructions; use stored price history in personal-investment-intelligence where testable.

## Exact rules
UNAVAILABLE: needs paid options bid/ask surfaces + earnings timestamps. If entitled: forecast IV surface ordinary vs earnings days, Event-LoRA vs linear/full-FT, break-even hit rate net of spread, no trading on stale quotes.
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
