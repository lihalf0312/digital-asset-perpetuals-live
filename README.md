# Digital asset perpetual futures · Live trading

English · [中文](README.zh-CN.md)

This project tracks a long–short portfolio of perpetual futures. The strategy compares contracts at the same point in time, ranks them by trend strength and takes positions at opposite ends of the ranking.

## How the ranking works

Two contracts can gain the same amount over a week and take very different paths. One may rise steadily while the other alternates between sharp gains and losses. The ranking accounts for both features of that comparison.

- **Return relative to volatility** measures the size of the move in relation to the contract’s own fluctuations.
- **Directional consistency** adjusts the score for how consistently prices move in one direction.

The portfolio targets five longs among the highest-ranked contracts and five shorts among the lowest-ranked ones. Position sizes depend on account equity, with isolated margin at 1× leverage. The counts describe the target portfolio. Contracts on the two sides can still differ in how they respond to a broad market move.

## Reading the live performance chart

![Cumulative return in blue and drawdown from peak equity in red](figs/en/live-nav.png)

The **blue line** tracks cumulative return from the start of the chart. Account equity includes unrealized gains and losses, trading fees and settled funding. Open positions can move the curve even when no trades close.

The **red line** tracks the decline from the highest equity observed so far. It returns to zero whenever equity reaches a new high.

For example, suppose a hypothetical account starts at 100, rises to 120 and then falls to 108. It is still up 8% from the start, but it has lost 10% of its peak value. That is why the blue line can stay above zero while the red line falls.

Maximum drawdown uses observations five minutes apart. If equity drops and recovers between two observations, the chart can miss the lowest point. The chart has no start or end date, so the return shown covers an unspecified period.
