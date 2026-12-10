# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 47 | -44111.63 [-52380.86, -36046.44] (negative) | -44691.46 [-53046.00, -36548.34] (negative) | 0/47 | -23.849 [-26.143, -21.755] | -3873.96 [-9981.21, 895.66] (not established) |
| [AMZN](AMZN/summary.md) | 47 | -39529.49 [-47643.19, -32219.80] (negative) | -39849.78 [-48030.61, -32525.77] (negative) | 0/47 | -19.839 [-22.710, -17.307] | 448.59 [-8913.85, 9759.39] (not established) |
| [GOOG](GOOG/summary.md) | 47 | -37656.96 [-46099.92, -30242.42] (negative) | -37939.41 [-46361.27, -30449.49] (negative) | 0/47 | -28.085 [-30.962, -25.320] | 5822.33 [-154.33, 13251.06] (not established) |
| [INTC](INTC/summary.md) | 47 | -8731.10 [-11276.91, -6397.83] (negative) | -8767.37 [-11420.76, -6361.55] (negative) | 0/47 | -8.775 [-10.452, -7.263] | 1102.71 [-1011.02, 3264.55] (not established) |
| [MSFT](MSFT/summary.md) | 47 | -112600.02 [-134619.18, -93020.87] (negative) | -113177.30 [-135223.87, -93648.22] (negative) | 0/47 | -57.055 [-66.813, -48.267] | 9940.00 [1233.70, 19546.34] (positive) |
