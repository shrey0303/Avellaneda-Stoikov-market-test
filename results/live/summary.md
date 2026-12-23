# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 56 | -44112.99 [-51668.07, -36862.45] (negative) | -44667.06 [-52331.67, -37377.93] (negative) | 0/56 | -23.434 [-25.503, -21.361] | -1993.54 [-7156.58, 2227.61] (not established) |
| [AMZN](AMZN/summary.md) | 56 | -39336.55 [-46249.42, -32874.52] (negative) | -39734.72 [-46681.97, -33239.29] (negative) | 0/56 | -19.850 [-22.407, -17.724] | -944.94 [-9049.36, 7446.46] (not established) |
| [GOOG](GOOG/summary.md) | 56 | -34591.49 [-41715.89, -27785.28] (negative) | -34864.37 [-41944.67, -28068.96] (negative) | 1/56 | -27.336 [-29.808, -24.764] | 4085.95 [-1378.08, 11165.79] (not established) |
| [INTC](INTC/summary.md) | 56 | -7607.04 [-9914.30, -5547.15] (negative) | -7618.70 [-10028.97, -5504.11] (negative) | 0/56 | -8.181 [-9.734, -6.814] | 1018.84 [-811.42, 2800.69] (not established) |
| [MSFT](MSFT/summary.md) | 56 | -102884.56 [-122476.83, -85491.36] (negative) | -103331.74 [-122988.47, -85910.07] (negative) | 1/56 | -52.843 [-61.551, -45.298] | 8858.79 [1207.75, 16730.03] (positive) |
