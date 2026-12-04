# Digital Asset Perpetual Futures: Live Quantitative Trading

English · [中文](README.zh-CN.md)

## Strategy

The strategy ranks perpetual contracts cross-sectionally using returns relative to volatility and the consistency of their trend direction. It takes long and short positions from opposite ends of the ranking.

| Component | Setup |
|---|---|
| Signal | Score returns relative to volatility, then adjust for directional consistency |
| Portfolio | Target five longs and five shorts, sized from equity at 1× isolated margin |
| Performance | Measure cumulative return on account equity and drawdown from the running equity peak |

## Live performance

![Live equity and drawdown](figs/en/live-nav.png)

Equity reflects unrealized P&L, trading fees, and settled funding. Maximum drawdown is measured at five-minute valuation points.
