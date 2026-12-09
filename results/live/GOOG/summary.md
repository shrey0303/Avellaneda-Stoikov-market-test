# GOOG: Avellaneda-Stoikov on real IEX data, day by day

- Traded days: 46 (2026-10-02 to 2026-12-08)
- Calibration-only days: 2; days without IEX data: 1

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

## Headline

Inventory strategy, risk aversion 2 ticks per lot.

- **conservative**: mean daily P&L -37016.32 [-45128.06, -29388.48] dollars (negative); 0 of 46 days positive; 3207 fills a day; 5 s markout -28.126 [-31.208, -25.487] ticks per fill (negative is against us).
- **optimistic**: mean daily P&L -37290.97 [-45454.65, -29670.93] dollars (negative); 0 of 46 days positive; 3395 fills a day; 5 s markout -27.204 [-30.169, -24.624] ticks per fill (negative is against us).

## Every setting

Mean over days, 95% bootstrap interval over days in brackets.

| rule | strategy | risk aversion (ticks) | daily P&L ($) | verdict | positive days | fills/day | 5 s markout (ticks) |
|---|---|---|---|---|---|---|---|
| conservative | inventory | 1 | -38095.73 [-46775.51, -29959.66] | negative | 0/46 | 3219 | -27.892 [-31.000, -25.226] |
| conservative | symmetric | 1 | -42665.01 [-55408.98, -31242.44] | negative | 1/46 | 3149 | -27.312 [-30.431, -24.617] |
| conservative | inventory | 2 | -37016.32 [-45128.06, -29388.48] | negative | 0/46 | 3207 | -28.126 [-31.208, -25.487] |
| conservative | symmetric | 2 | -42153.12 [-54767.28, -30815.28] | negative | 1/46 | 3108 | -27.527 [-30.684, -24.814] |
| conservative | inventory | 4 | -35354.07 [-43055.42, -28258.90] | negative | 0/46 | 3116 | -28.611 [-31.650, -25.898] |
| conservative | symmetric | 4 | -41591.76 [-54155.07, -30318.32] | negative | 1/46 | 3033 | -27.930 [-31.132, -25.163] |
| optimistic | inventory | 1 | -38319.71 [-47019.11, -30213.29] | negative | 0/46 | 3412 | -26.961 [-29.905, -24.374] |
| optimistic | symmetric | 1 | -42986.88 [-56079.82, -31447.29] | negative | 2/46 | 3325 | -26.421 [-29.402, -23.848] |
| optimistic | inventory | 2 | -37290.97 [-45454.65, -29670.93] | negative | 0/46 | 3395 | -27.204 [-30.169, -24.624] |
| optimistic | symmetric | 2 | -42707.76 [-55799.90, -31251.38] | negative | 1/46 | 3277 | -26.627 [-29.623, -24.017] |
| optimistic | inventory | 4 | -35679.57 [-43412.78, -28557.61] | negative | 0/46 | 3303 | -27.627 [-30.552, -25.015] |
| optimistic | symmetric | 4 | -42104.25 [-54845.50, -30759.50] | negative | 1/46 | 3190 | -27.068 [-30.133, -24.414] |

## Does inventory control help?

Daily P&L of the inventory strategy minus the symmetric one, paired by day.

| rule | risk aversion (ticks) | inventory minus symmetric ($/day) | verdict |
|---|---|---|---|
| conservative | 1 | 4569.28 [-779.66, 11640.16] | not established |
| conservative | 2 | 5136.81 [-795.29, 12905.94] | not established |
| conservative | 4 | 6237.69 [-110.53, 14474.21] | not established |
| optimistic | 1 | 4667.17 [-850.24, 11953.67] | not established |
| optimistic | 2 | 5416.79 [-658.48, 13517.59] | not established |
| optimistic | 4 | 6424.68 [-50.00, 14776.37] | not established |

## Day by day

Inventory strategy at 2 ticks.

![Cumulative P&L](cumulative_pnl.svg)

| date | sigma ($/sqrt s) | A / k (conservative) | P&L conservative ($) | P&L optimistic ($) | fills (cons.) | 5 s markout (ticks, cons.) | IEX data |
|---|---|---|---|---|---|---|---|
| 2026-10-01 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-02 | 0.06399 | 0.1467 / 15.3 | -11239.88 | -11388.79 | 2611 | -14.894 | 100% quoted, 6767 trades |
| 2026-10-05 | 0.06162 | 0.1095 / 12.5 | -22660.49 | -22799.99 | 2604 | -17.254 | 100% quoted, 9105 trades |
| 2026-10-06 | 0.05802 | 0.1063 / 11.7 | -15860.42 | -16278.82 | 2137 | -16.669 | 100% quoted, 5468 trades |
| 2026-10-07 | 0.05532 | 0.0954 / 10.7 | -31484.55 | -31831.84 | 2531 | -28.992 | 100% quoted, 6416 trades |
| 2026-10-08 | 0.06492 | 0.0900 / 9.8 | -100703.35 | -101842.43 | 3797 | -34.179 | 100% quoted, 7026 trades |
| 2026-10-09 | 0.07586 | 0.0759 / 6.7 | -15241.87 | -16035.32 | 2180 | -26.736 | 100% quoted, 6154 trades |
| 2026-10-12 | 0.08256 | 0.0739 / 6.1 | -26412.27 | -26445.74 | 1682 | -34.199 | 100% quoted, 4728 trades |
| 2026-10-13 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-14 | 0.09808 | 0.0677 / 4.8 | -19385.65 | -20284.38 | 2738 | -22.659 | 100% quoted, 8865 trades |
| 2026-10-15 | 0.09592 | 0.0710 / 4.4 | -8858.35 | -9745.90 | 1481 | -31.364 | 100% quoted, 8160 trades |
| 2026-10-16 | 0.08691 | 0.0722 / 5.4 | -43782.76 | -44302.42 | 1600 | -44.858 | 100% quoted, 5455 trades |
| 2026-10-19 | 0.09084 | 0.0722 / 5.5 | -27282.03 | -27296.19 | 2210 | -31.606 | 100% quoted, 8489 trades |
| 2026-10-20 | 0.08560 | 0.0785 / 5.9 | -7612.79 | -7549.54 | 1130 | -29.259 | 100% quoted, 5946 trades |
| 2026-10-21 | 0.07767 | 0.0768 / 6.5 | -47241.28 | -47395.18 | 2420 | -42.704 | 100% quoted, 13763 trades |
| 2026-10-22 | 0.07724 | 0.0850 / 8.0 | -14284.81 | -14767.99 | 1900 | -20.943 | 100% quoted, 13497 trades |
| 2026-10-23 | 0.07514 | 0.0958 / 9.9 | -37735.46 | -37867.06 | 1686 | -53.034 | 100% quoted, 7250 trades |
| 2026-10-26 | 0.07559 | 0.0996 / 11.0 | -5240.29 | -5308.07 | 1040 | -19.956 | 100% quoted, 9506 trades |
| 2026-10-27 | 0.07083 | 0.1011 / 13.5 | -14483.97 | -14641.41 | 1896 | -22.055 | 100% quoted, 12353 trades |
| 2026-10-28 | 0.07165 | 0.1110 / 15.2 | -31726.94 | -31676.03 | 2827 | -37.105 | 100% quoted, 14360 trades |
| 2026-10-29 | 0.06874 | 0.1113 / 17.1 | -78447.10 | -78681.18 | 11138 | -15.240 | 100% quoted, 54450 trades |
| 2026-10-30 | 0.07053 | 0.1515 / 16.2 | -39931.14 | -40085.30 | 9481 | -14.111 | 100% quoted, 22459 trades |
| 2026-11-02 | 0.05372 | 0.1789 / 13.8 | -27436.51 | -27646.05 | 3357 | -24.125 | 100% quoted, 14707 trades |
| 2026-11-03 | 0.05796 | 0.1885 / 13.5 | -13817.08 | -13773.35 | 1798 | -26.543 | 100% quoted, 11721 trades |
| 2026-11-04 | 0.05592 | 0.1876 / 13.6 | -27997.24 | -28948.83 | 5549 | -23.177 | 100% quoted, 20045 trades |
| 2026-11-05 | 0.05309 | 0.1942 / 12.8 | -135518.99 | -136168.92 | 6852 | -44.736 | 100% quoted, 21473 trades |
| 2026-11-06 | 0.06552 | 0.1636 / 11.2 | -53632.78 | -53471.79 | 2571 | -45.366 | 100% quoted, 10795 trades |
| 2026-11-09 | 0.07127 | 0.1425 / 13.2 | -34997.31 | -35127.24 | 3776 | -17.760 | 100% quoted, 14482 trades |
| 2026-11-10 | 0.07227 | 0.1397 / 11.9 | -39429.17 | -39506.73 | 4476 | -22.864 | 100% quoted, 11153 trades |
| 2026-11-11 | 0.07838 | 0.1387 / 9.4 | -22274.87 | -22434.01 | 2598 | -16.683 | 100% quoted, 14215 trades |
| 2026-11-12 | 0.07707 | 0.1302 / 9.4 | -31153.76 | -31172.15 | 4227 | -20.975 | 100% quoted, 15450 trades |
| 2026-11-13 | 0.06975 | 0.1167 / 8.6 | -43874.19 | -45419.14 | 3613 | -24.181 | 100% quoted, 11223 trades |
| 2026-11-16 | 0.07074 | 0.1158 / 7.3 | -64701.93 | -64791.04 | 2621 | -40.152 | 100% quoted, 11213 trades |
| 2026-11-17 | 0.08289 | 0.1090 / 6.8 | -21807.49 | -22257.33 | 2082 | -26.996 | 100% quoted, 13248 trades |
| 2026-11-18 | 0.08424 | 0.1098 / 7.8 | -20776.91 | -20798.03 | 1366 | -34.399 | 100% quoted, 15007 trades |
| 2026-11-19 | 0.08468 | 0.1090 / 8.5 | -119742.99 | -120109.10 | 3816 | -36.841 | 100% quoted, 11809 trades |
| 2026-11-20 | 0.10467 | 0.1077 / 8.3 | -49479.42 | -49753.96 | 3880 | -38.365 | 100% quoted, 24000 trades |
| 2026-11-23 | 0.10575 | 0.1254 / 9.9 | -34107.93 | -34402.36 | 3976 | -21.278 | 100% quoted, 14024 trades |
| 2026-11-24 | 0.09854 | 0.1343 / 10.1 | -24105.85 | -24463.36 | 2661 | -19.500 | 100% quoted, 13760 trades |
| 2026-11-25 | 0.09429 | 0.1368 / 10.5 | -71777.83 | -71885.01 | 4644 | -42.938 | 100% quoted, 16590 trades |
| 2026-11-26 | no IEX data |  |  |  |  |  |  |
| 2026-11-27 | 0.11373 | 0.1474 / 9.2 | -17508.30 | -17395.63 | 2289 | -21.976 | 100% quoted, 7560 trades |
| 2026-11-30 | 0.09200 | 0.1375 / 10.2 | -31620.24 | -31445.36 | 4698 | -17.603 | 100% quoted, 14171 trades |
| 2026-12-01 | 0.08679 | 0.1264 / 8.8 | -57830.06 | -57555.21 | 4808 | -30.764 | 100% quoted, 17290 trades |
| 2026-12-02 | 0.08498 | 0.1312 / 9.1 | -18790.15 | -18959.15 | 2025 | -22.523 | 100% quoted, 11257 trades |
| 2026-12-03 | 0.08267 | 0.1266 / 9.1 | -30284.43 | -30193.96 | 2805 | -24.114 | 100% quoted, 9216 trades |
| 2026-12-04 | 0.05715 | 0.1114 / 8.9 | -34115.39 | -34072.35 | 1881 | -48.599 | 100% quoted, 12277 trades |
| 2026-12-07 | 0.07027 | 0.1199 / 9.8 | -36190.88 | -36668.72 | 2939 | -21.854 | 100% quoted, 10244 trades |
| 2026-12-08 | 0.07541 | 0.1113 / 10.3 | -40163.41 | -40742.30 | 3104 | -21.675 | 100% quoted, 9559 trades |
