# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 58 | -44517.35 [-51880.82, -37900.33] (negative) | -45107.16 [-52506.32, -38456.86] (negative) | 0/58 | -24.296 [-26.824, -22.117] | -2150.57 [-7202.32, 1855.93] (not established) |
| [AMZN](AMZN/summary.md) | 58 | -38361.10 [-45053.07, -32113.51] (negative) | -38756.65 [-45512.79, -32487.97] (negative) | 0/58 | -19.621 [-22.112, -17.612] | -834.15 [-8814.46, 7224.45] (not established) |
| [GOOG](GOOG/summary.md) | 58 | -33588.33 [-40816.63, -27100.75] (negative) | -33870.38 [-41093.15, -27394.32] (negative) | 1/58 | -26.676 [-29.295, -24.174] | 3926.48 [-1728.20, 9829.85] (not established) |
| [INTC](INTC/summary.md) | 58 | -7355.72 [-9646.95, -5319.24] (negative) | -7366.22 [-9730.53, -5255.60] (negative) | 0/58 | -8.017 [-9.574, -6.638] | 982.71 [-683.40, 2829.10] (not established) |
| [MSFT](MSFT/summary.md) | 58 | -101110.69 [-118974.29, -84173.70] (negative) | -101549.40 [-119403.85, -84480.95] (negative) | 1/58 | -52.240 [-60.658, -44.997] | 8551.80 [1633.99, 16288.94] (positive) |
