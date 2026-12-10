# V6 Historical Strategy Backtest

- Version: V6
- Rows: 55
- Plan rows: 16
- No-plan rows: 14
- Trend-blocked rows: 25
- Error rows: 0
- Adaptive target exit rate: 25.0%
- Full-entry rate: 56.2%
- Partial-exit rate: 100.0%

## Exit types
- deterioration: 9 (56.2%)
- target: 4 (25.0%)
- stop_loss: 3 (18.8%)

## Horizon evidence
- 12M: plans 4, target 0.0%, mean partial -3.11%
- 3M: plans 1, target 100.0%, mean partial 48.55%
- 9M: plans 1, target 0.0%, mean partial 20.98%
- 24M: plans 5, target 0.0%, mean partial -5.42%
- 18M: plans 4, target 75.0%, mean partial 13.16%
- 36M: plans 1, target 0.0%, mean partial -8.04%

## Partial-position outcome
- Mean: 4.66%
- Median: 2.30%
- Positive outcome rate: 56.2%
- Mean additional capital deployed: ₹13,114
- Median additional capital deployed: ₹9,640

## V6 changes
- Blocks new averaging plans when the decision-date trend is deteriorating.
- Replaces the unreachable full forecast target with an adaptive target anchored to the forecast and a 5% minimum.
- Preserves T+1 fills, partial entries, 15% stop-loss, deterioration exit and timeout.
- Historical results are evidence for research, not a guarantee of future returns.
