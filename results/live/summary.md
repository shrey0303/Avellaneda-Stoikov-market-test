# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 43 | -44545.26 [-53691.34, -35862.79] (negative) | -45071.22 [-54316.54, -36376.93] (negative) | 0/43 | -23.233 [-25.534, -20.930] | -3682.63 [-10181.58, 1441.82] (not established) |
| [AMZN](AMZN/summary.md) | 43 | -40412.49 [-49118.20, -32303.22] (negative) | -40741.84 [-49495.47, -32606.62] (negative) | 0/43 | -20.174 [-23.387, -17.573] | 1553.73 [-7629.91, 11155.99] (not established) |
| [GOOG](GOOG/summary.md) | 43 | -37029.79 [-46165.97, -29045.80] (negative) | -37300.03 [-46391.02, -29321.57] (negative) | 0/43 | -27.946 [-30.986, -25.129] | 4694.87 [-2190.80, 13067.88] (not established) |
| [INTC](INTC/summary.md) | 43 | -7963.81 [-10317.78, -5820.14] (negative) | -7954.96 [-10404.27, -5740.39] (negative) | 0/43 | -7.856 [-9.289, -6.564] | 439.73 [-1425.87, 2181.47] (not established) |
| [MSFT](MSFT/summary.md) | 43 | -117260.93 [-140399.97, -96078.99] (negative) | -117860.79 [-141018.17, -96525.96] (negative) | 0/43 | -59.711 [-69.977, -50.692] | 8702.01 [-257.50, 17932.66] (not established) |
