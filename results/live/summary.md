# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 51 | -43017.81 [-51114.49, -35767.26] (negative) | -43582.68 [-51766.84, -36330.75] (negative) | 0/51 | -23.472 [-25.523, -21.343] | -3095.04 [-8829.57, 1150.21] (not established) |
| [AMZN](AMZN/summary.md) | 51 | -38703.87 [-46476.35, -32149.01] (negative) | -39045.92 [-46785.54, -32449.29] (negative) | 0/51 | -19.654 [-22.119, -17.364] | -571.91 [-9277.06, 8054.63] (not established) |
| [GOOG](GOOG/summary.md) | 51 | -36382.86 [-44508.98, -29461.34] (negative) | -36644.75 [-44824.91, -29754.66] (negative) | 0/51 | -27.775 [-30.669, -25.142] | 4871.20 [-1101.43, 11722.05] (not established) |
| [INTC](INTC/summary.md) | 51 | -8251.17 [-10768.57, -6088.14] (negative) | -8279.63 [-10895.05, -6041.21] (negative) | 0/51 | -8.640 [-10.225, -7.140] | 1119.50 [-754.98, 3124.86] (not established) |
| [MSFT](MSFT/summary.md) | 51 | -107169.45 [-127642.18, -88758.76] (negative) | -107674.07 [-128211.97, -89080.88] (negative) | 1/51 | -55.087 [-64.329, -46.835] | 9205.30 [860.71, 18199.06] (positive) |
