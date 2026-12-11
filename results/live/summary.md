# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 48 | -43741.74 [-52128.51, -35767.43] (negative) | -44313.07 [-52714.79, -36236.30] (negative) | 0/48 | -23.888 [-26.140, -21.738] | -3552.65 [-9021.57, 1031.60] (not established) |
| [AMZN](AMZN/summary.md) | 48 | -39016.75 [-46978.93, -31515.14] (negative) | -39334.48 [-47384.74, -31784.24] (negative) | 0/48 | -19.754 [-22.437, -17.332] | -910.69 [-10205.91, 8296.29] (not established) |
| [GOOG](GOOG/summary.md) | 48 | -37014.35 [-44900.28, -29753.57] (negative) | -37275.79 [-45177.56, -29997.60] (negative) | 0/48 | -27.985 [-30.713, -25.396] | 4941.32 [-1483.16, 13031.26] (not established) |
| [INTC](INTC/summary.md) | 48 | -8587.31 [-11119.68, -6293.15] (negative) | -8620.53 [-11245.31, -6233.12] (negative) | 0/48 | -8.712 [-10.464, -7.165] | 1096.64 [-910.07, 3099.83] (not established) |
| [MSFT](MSFT/summary.md) | 48 | -113075.66 [-133752.37, -93767.96] (negative) | -113625.69 [-134333.18, -94302.33] (negative) | 0/48 | -56.903 [-66.410, -48.470] | 10206.20 [1613.78, 19380.74] (positive) |
