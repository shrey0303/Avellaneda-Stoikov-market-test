# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 45 | -44787.44 [-53540.66, -36553.60] (negative) | -45336.86 [-54121.50, -37035.70] (negative) | 0/45 | -23.748 [-26.196, -21.576] | -3772.75 [-9706.64, 1209.44] (not established) |
| [AMZN](AMZN/summary.md) | 45 | -39985.60 [-48197.86, -32589.50] (negative) | -40320.41 [-48552.78, -32804.69] (negative) | 0/45 | -19.952 [-22.925, -17.569] | 727.11 [-8672.80, 10589.97] (not established) |
| [GOOG](GOOG/summary.md) | 45 | -36946.38 [-45614.30, -29740.70] (negative) | -37214.27 [-45997.69, -29978.78] (negative) | 0/45 | -28.270 [-31.252, -25.552] | 4756.99 [-1400.65, 12796.33] (not established) |
| [INTC](INTC/summary.md) | 45 | -8617.42 [-11289.27, -6228.51] (negative) | -8637.19 [-11364.24, -6186.09] (negative) | 0/45 | -8.230 [-9.762, -6.887] | 1120.39 [-1025.56, 3556.67] (not established) |
| [MSFT](MSFT/summary.md) | 45 | -113735.82 [-135170.13, -94567.80] (negative) | -114314.76 [-135709.62, -95070.57] (negative) | 0/45 | -58.503 [-68.379, -50.121] | 8524.01 [-129.48, 18209.08] (not established) |
