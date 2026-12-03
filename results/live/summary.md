# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 42 | -43464.29 [-53152.60, -34572.59] (negative) | -43983.44 [-53720.43, -35004.16] (negative) | 0/42 | -23.253 [-25.741, -20.922] | -3968.84 [-10717.93, 1269.79] (not established) |
| [AMZN](AMZN/summary.md) | 42 | -40105.06 [-49405.63, -31904.93] (negative) | -40436.03 [-49799.63, -32128.64] (negative) | 0/42 | -19.996 [-23.113, -17.229] | 1188.02 [-8724.65, 10754.47] (not established) |
| [GOOG](GOOG/summary.md) | 42 | -37190.39 [-46343.20, -28904.04] (negative) | -37469.22 [-46604.16, -29143.42] (negative) | 0/42 | -28.037 [-31.067, -25.197] | 4744.99 [-2418.95, 13378.94] (not established) |
| [INTC](INTC/summary.md) | 42 | -8071.95 [-10609.24, -5940.45] (negative) | -8065.88 [-10702.91, -5853.43] (negative) | 0/42 | -7.895 [-9.416, -6.545] | 553.46 [-1292.77, 2369.37] (not established) |
| [MSFT](MSFT/summary.md) | 42 | -117796.85 [-141839.19, -96278.56] (negative) | -118415.46 [-142492.28, -96811.45] (negative) | 0/42 | -60.193 [-71.209, -51.002] | 8026.18 [-797.21, 18107.21] (not established) |
