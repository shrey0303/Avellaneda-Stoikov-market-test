# GOOG: Avellaneda-Stoikov on real IEX data, day by day

- Traded days: 58 (2026-10-02 to 2026-12-24)
- Calibration-only days: 2; days without IEX data: 2

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

## Headline

Inventory strategy, risk aversion 2 ticks per lot.

- **conservative**: mean daily P&L -33588.33 [-40816.63, -27100.75] dollars (negative); 1 of 58 days positive; 3043 fills a day; 5 s markout -26.676 [-29.295, -24.174] ticks per fill (negative is against us).
- **optimistic**: mean daily P&L -33870.38 [-41093.15, -27394.32] dollars (negative); 1 of 58 days positive; 3224 fills a day; 5 s markout -25.838 [-28.347, -23.361] ticks per fill (negative is against us).

## Every setting

Mean over days, 95% bootstrap interval over days in brackets.

| rule | strategy | risk aversion (ticks) | daily P&L ($) | verdict | positive days | fills/day | 5 s markout (ticks) |
|---|---|---|---|---|---|---|---|
| conservative | inventory | 1 | -34509.94 [-42068.08, -27564.58] | negative | 2/58 | 3057 | -26.391 [-28.963, -23.899] |
| conservative | symmetric | 1 | -37977.65 [-48708.52, -27567.87] | negative | 3/58 | 3012 | -25.681 [-28.338, -23.181] |
| conservative | inventory | 2 | -33588.33 [-40816.63, -27100.75] | negative | 1/58 | 3043 | -26.676 [-29.295, -24.174] |
| conservative | symmetric | 2 | -37514.81 [-48178.17, -27165.11] | negative | 3/58 | 2974 | -25.876 [-28.549, -23.356] |
| conservative | inventory | 4 | -31894.07 [-38657.35, -25801.73] | negative | 1/58 | 2957 | -27.198 [-29.828, -24.598] |
| conservative | symmetric | 4 | -37015.07 [-47602.93, -26650.43] | negative | 3/58 | 2902 | -26.230 [-28.930, -23.681] |
| optimistic | inventory | 1 | -34768.78 [-42287.37, -27865.40] | negative | 2/58 | 3241 | -25.542 [-28.046, -23.119] |
| optimistic | symmetric | 1 | -38246.79 [-49159.52, -27715.43] | negative | 4/58 | 3182 | -24.868 [-27.443, -22.480] |
| optimistic | inventory | 2 | -33870.38 [-41093.15, -27394.32] | negative | 1/58 | 3224 | -25.838 [-28.347, -23.361] |
| optimistic | symmetric | 2 | -38009.29 [-48898.33, -27486.24] | negative | 3/58 | 3137 | -25.060 [-27.642, -22.643] |
| optimistic | inventory | 4 | -32169.49 [-38961.87, -26044.21] | negative | 1/58 | 3135 | -26.257 [-28.816, -23.736] |
| optimistic | symmetric | 4 | -37446.45 [-48202.83, -27077.92] | negative | 3/58 | 3054 | -25.460 [-28.105, -22.997] |

## Does inventory control help?

Daily P&L of the inventory strategy minus the symmetric one, paired by day.

| rule | risk aversion (ticks) | inventory minus symmetric ($/day) | verdict |
|---|---|---|---|
| conservative | 1 | 3467.71 [-1530.82, 8944.48] | not established |
| conservative | 2 | 3926.48 [-1728.20, 9829.85] | not established |
| conservative | 4 | 5121.00 [-1001.28, 11557.94] | not established |
| optimistic | 1 | 3478.02 [-1745.98, 9166.32] | not established |
| optimistic | 2 | 4138.91 [-1703.37, 10361.18] | not established |
| optimistic | 4 | 5276.96 [-928.22, 11931.83] | not established |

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
| 2026-12-09 | 0.07771 | 0.0981 / 9.5 | -67126.79 | -67767.69 | 3374 | -26.189 | 100% quoted, 10533 trades |
| 2026-12-10 | 0.08810 | 0.0986 / 8.1 | -6811.35 | -6085.65 | 2443 | -23.269 | 100% quoted, 12242 trades |
| 2026-12-11 | 0.08601 | 0.1052 / 8.0 | -28953.92 | -29267.21 | 3697 | -17.158 | 100% quoted, 14456 trades |
| 2026-12-14 | 0.07887 | 0.1096 / 6.8 | -42598.16 | -42849.86 | 2629 | -41.318 | 100% quoted, 11146 trades |
| 2026-12-15 | 0.07823 | 0.1113 / 7.2 | -7285.14 | -7527.02 | 2061 | -14.798 | 100% quoted, 8616 trades |
| 2026-12-16 | 0.07248 | 0.1102 / 7.6 | -8486.70 | -8828.17 | 1265 | -28.854 | 100% quoted, 10131 trades |
| 2026-12-17 | 0.05963 | 0.1085 / 9.3 | -5349.23 | -5883.71 | 1565 | -21.162 | 100% quoted, 16781 trades |
| 2026-12-18 | 0.05650 | 0.1105 / 11.9 | -10944.77 | -10719.72 | 1841 | -17.109 | 100% quoted, 11645 trades |
| 2026-12-21 | 0.05115 | 0.1065 / 14.0 | -61126.00 | -61623.87 | 3768 | -20.736 | 100% quoted, 9800 trades |
| 2026-12-22 | 0.05687 | 0.1037 / 12.8 | 4309.19 | 3532.74 | 3155 | -26.422 | 100% quoted, 5546 trades |
| 2026-12-23 | 0.06718 | 0.0988 / 12.1 | -4479.59 | -4946.12 | 1636 | -5.926 | 100% quoted, 5250 trades |
| 2026-12-24 | 0.06492 | 0.0901 / 10.9 | -6520.08 | -7131.31 | 1574 | -10.442 | 100% quoted, 2647 trades |
| 2026-12-25 | no IEX data |  |  |  |  |  |  |
