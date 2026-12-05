# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 44 | -44450.84 [-53756.43, -36217.90] (negative) | -44981.61 [-54351.53, -36752.38] (negative) | 0/44 | -23.379 [-25.636, -21.282] | -3687.21 [-10081.10, 1239.38] (not established) |
| [AMZN](AMZN/summary.md) | 44 | -40209.65 [-48594.59, -32391.73] (negative) | -40537.90 [-48913.19, -32677.57] (negative) | 0/44 | -20.092 [-23.143, -17.573] | -156.82 [-9286.87, 9584.22] (not established) |
| [GOOG](GOOG/summary.md) | 44 | -36963.55 [-45372.44, -29448.36] (negative) | -37226.67 [-45658.16, -29724.98] (negative) | 0/44 | -28.415 [-31.531, -25.392] | 4566.35 [-1799.62, 13496.71] (not established) |
| [INTC](INTC/summary.md) | 44 | -8638.19 [-11234.72, -6159.34] (negative) | -8658.52 [-11334.81, -6081.02] (negative) | 0/44 | -8.056 [-9.443, -6.730] | 1149.50 [-1032.26, 3449.19] (not established) |
| [MSFT](MSFT/summary.md) | 44 | -115475.79 [-137428.18, -95927.31] (negative) | -116070.81 [-138261.26, -96447.20] (negative) | 0/44 | -59.277 [-69.407, -50.436] | 8714.04 [162.12, 18771.45] (positive) |
