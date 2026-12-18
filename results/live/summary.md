# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 53 | -43732.43 [-51661.03, -36314.72] (negative) | -44274.42 [-52214.08, -36791.20] (negative) | 0/53 | -23.280 [-25.345, -21.295] | -2747.80 [-8221.40, 1358.42] (not established) |
| [AMZN](AMZN/summary.md) | 53 | -39311.76 [-46756.13, -32230.47] (negative) | -39653.23 [-47049.99, -32569.63] (negative) | 0/53 | -19.795 [-22.537, -17.644] | -265.69 [-8795.72, 8158.82] (not established) |
| [GOOG](GOOG/summary.md) | 53 | -35270.98 [-43188.69, -28495.69] (negative) | -35539.51 [-43481.75, -28747.02] (negative) | 0/53 | -27.671 [-30.488, -25.147] | 4586.94 [-1044.80, 11858.19] (not established) |
| [INTC](INTC/summary.md) | 53 | -7981.64 [-10461.79, -5912.21] (negative) | -7998.61 [-10596.49, -5845.22] (negative) | 0/53 | -8.432 [-10.091, -7.050] | 1104.74 [-691.35, 3104.76] (not established) |
| [MSFT](MSFT/summary.md) | 53 | -106489.82 [-127446.35, -87756.52] (negative) | -106969.28 [-128041.43, -88102.77] (negative) | 1/53 | -54.392 [-63.004, -46.676] | 9746.38 [2070.63, 18004.61] (positive) |
