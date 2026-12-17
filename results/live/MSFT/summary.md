# MSFT: Avellaneda-Stoikov on real IEX data, day by day

- Traded days: 52 (2026-10-02 to 2026-12-16)
- Calibration-only days: 2; days without IEX data: 1

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

## Headline

Inventory strategy, risk aversion 2 ticks per lot.

- **conservative**: mean daily P&L -106598.01 [-127424.96, -88252.64] dollars (negative); 1 of 52 days positive; 4893 fills a day; 5 s markout -54.792 [-63.986, -46.657] ticks per fill (negative is against us).
- **optimistic**: mean daily P&L -107098.25 [-127978.99, -88681.22] dollars (negative); 1 of 52 days positive; 5088 fills a day; 5 s markout -53.251 [-62.351, -45.335] ticks per fill (negative is against us).

## Every setting

Mean over days, 95% bootstrap interval over days in brackets.

| rule | strategy | risk aversion (ticks) | daily P&L ($) | verdict | positive days | fills/day | 5 s markout (ticks) |
|---|---|---|---|---|---|---|---|
| conservative | inventory | 1 | -109352.75 [-129951.21, -90530.31] | negative | 1/52 | 4839 | -54.838 [-64.228, -46.533] |
| conservative | symmetric | 1 | -116613.52 [-141784.91, -94920.09] | negative | 2/52 | 4754 | -54.229 [-63.817, -45.824] |
| conservative | inventory | 2 | -106598.01 [-127424.96, -88252.64] | negative | 1/52 | 4893 | -54.792 [-63.986, -46.657] |
| conservative | symmetric | 2 | -116167.91 [-141039.68, -94586.58] | negative | 2/52 | 4715 | -54.525 [-64.141, -46.052] |
| conservative | inventory | 4 | -102236.68 [-122685.06, -84367.92] | negative | 1/52 | 4867 | -55.347 [-64.447, -47.208] |
| conservative | symmetric | 4 | -115457.28 [-140352.54, -93869.77] | negative | 2/52 | 4636 | -55.076 [-64.819, -46.536] |
| optimistic | inventory | 1 | -109949.85 [-130760.81, -91103.28] | negative | 1/52 | 5040 | -53.183 [-62.410, -45.190] |
| optimistic | symmetric | 1 | -117389.65 [-142506.04, -95546.44] | negative | 2/52 | 4949 | -52.543 [-61.781, -44.488] |
| optimistic | inventory | 2 | -107098.25 [-127978.99, -88681.22] | negative | 1/52 | 5088 | -53.251 [-62.351, -45.335] |
| optimistic | symmetric | 2 | -116935.59 [-141845.58, -95165.38] | negative | 2/52 | 4902 | -52.914 [-62.204, -44.806] |
| optimistic | inventory | 4 | -102662.47 [-123279.97, -84757.02] | negative | 1/52 | 5058 | -53.847 [-62.952, -45.949] |
| optimistic | symmetric | 4 | -116104.04 [-141016.37, -94434.22] | negative | 2/52 | 4816 | -53.620 [-63.081, -45.339] |

## Does inventory control help?

Daily P&L of the inventory strategy minus the symmetric one, paired by day.

| rule | risk aversion (ticks) | inventory minus symmetric ($/day) | verdict |
|---|---|---|---|
| conservative | 1 | 7260.77 [1095.00, 14112.86] | positive |
| conservative | 2 | 9569.90 [1754.03, 18004.47] | positive |
| conservative | 4 | 13220.60 [4474.07, 23152.63] | positive |
| optimistic | 1 | 7439.80 [962.34, 14468.18] | positive |
| optimistic | 2 | 9837.34 [1885.48, 18445.28] | positive |
| optimistic | 4 | 13441.57 [4606.66, 23342.17] | positive |

## Day by day

Inventory strategy at 2 ticks.

![Cumulative P&L](cumulative_pnl.svg)

| date | sigma ($/sqrt s) | A / k (conservative) | P&L conservative ($) | P&L optimistic ($) | fills (cons.) | 5 s markout (ticks, cons.) | IEX data |
|---|---|---|---|---|---|---|---|
| 2026-10-01 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-02 | 0.09188 | 0.1438 / 7.8 | -65274.53 | -65888.49 | 2452 | -75.700 | 100% quoted, 13763 trades |
| 2026-10-05 | 0.12604 | 0.1347 / 8.9 | -79396.69 | -80419.49 | 4148 | -41.324 | 100% quoted, 16740 trades |
| 2026-10-06 | 0.11589 | 0.1348 / 9.1 | -52361.15 | -51868.89 | 4397 | -33.239 | 100% quoted, 13695 trades |
| 2026-10-07 | 0.10694 | 0.1325 / 8.9 | -16941.47 | -17240.57 | 2370 | -29.213 | 100% quoted, 13278 trades |
| 2026-10-08 | 0.09814 | 0.1282 / 9.5 | -89481.54 | -90269.51 | 3660 | -53.834 | 100% quoted, 17122 trades |
| 2026-10-09 | 0.11259 | 0.1277 / 9.8 | -75181.24 | -75637.03 | 3752 | -44.122 | 100% quoted, 12668 trades |
| 2026-10-12 | 0.11763 | 0.1272 / 9.6 | -113648.16 | -114515.77 | 3508 | -77.494 | 100% quoted, 12123 trades |
| 2026-10-13 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-14 | 0.13651 | 0.1311 / 8.8 | -69596.52 | -69191.59 | 4345 | -42.767 | 100% quoted, 19532 trades |
| 2026-10-15 | 0.14547 | 0.1440 / 8.5 | -129653.63 | -129815.96 | 4768 | -43.605 | 100% quoted, 13232 trades |
| 2026-10-16 | 0.14607 | 0.1387 / 7.6 | -304716.82 | -304893.28 | 6729 | -73.847 | 100% quoted, 17571 trades |
| 2026-10-19 | 0.17502 | 0.1457 / 6.6 | -111791.66 | -111739.96 | 5452 | -42.922 | 100% quoted, 13924 trades |
| 2026-10-20 | 0.16547 | 0.1530 / 6.2 | -116555.06 | -116739.68 | 4135 | -36.905 | 100% quoted, 9975 trades |
| 2026-10-21 | 0.17516 | 0.1369 / 5.5 | -44263.54 | -44228.99 | 3663 | -34.778 | 100% quoted, 10191 trades |
| 2026-10-22 | 0.17922 | 0.1220 / 4.2 | -71692.00 | -71831.55 | 5312 | -30.329 | 100% quoted, 16194 trades |
| 2026-10-23 | 0.17294 | 0.1301 / 4.3 | -170271.54 | -170360.20 | 3705 | -70.328 | 100% quoted, 11728 trades |
| 2026-10-26 | 0.15766 | 0.1219 / 4.4 | -111991.52 | -112232.53 | 5068 | -47.914 | 100% quoted, 15140 trades |
| 2026-10-27 | 0.16665 | 0.1211 / 4.1 | -71920.07 | -71868.73 | 3214 | -60.372 | 100% quoted, 12940 trades |
| 2026-10-28 | 0.16607 | 0.1255 / 5.0 | -77289.88 | -77398.54 | 4709 | -50.572 | 100% quoted, 20210 trades |
| 2026-10-29 | 0.16483 | 0.1436 / 5.9 | -228691.03 | -230438.36 | 9416 | -41.140 | 100% quoted, 26085 trades |
| 2026-10-30 | 0.16610 | 0.1508 / 5.3 | -236930.34 | -238485.83 | 7757 | -60.530 | 100% quoted, 22289 trades |
| 2026-11-02 | 0.17587 | 0.1638 / 4.8 | -213774.08 | -214981.01 | 6481 | -68.289 | 100% quoted, 21236 trades |
| 2026-11-03 | 0.17789 | 0.1685 / 4.6 | -289788.58 | -290776.71 | 4728 | -167.134 | 100% quoted, 21070 trades |
| 2026-11-04 | 0.25177 | 0.1814 / 4.9 | -170576.85 | -171138.72 | 7509 | -67.500 | 100% quoted, 36246 trades |
| 2026-11-05 | 0.25532 | 0.1943 / 4.5 | -317181.76 | -318012.39 | 8369 | -108.458 | 100% quoted, 35897 trades |
| 2026-11-06 | 0.27693 | 0.2128 / 5.1 | -168076.57 | -169699.00 | 3973 | -158.776 | 100% quoted, 20695 trades |
| 2026-11-09 | 0.28227 | 0.2084 / 5.8 | -44599.32 | -44083.31 | 2182 | -57.656 | 100% quoted, 19217 trades |
| 2026-11-10 | 0.27299 | 0.2066 / 7.1 | -77452.08 | -77383.12 | 4656 | -49.732 | 100% quoted, 22631 trades |
| 2026-11-11 | 0.20065 | 0.2051 / 6.9 | -78191.47 | -82311.30 | 5271 | -52.877 | 100% quoted, 24540 trades |
| 2026-11-12 | 0.19325 | 0.1913 / 7.4 | -67288.92 | -67736.27 | 3888 | -59.738 | 100% quoted, 16796 trades |
| 2026-11-13 | 0.16619 | 0.1631 / 8.2 | -95933.41 | -97723.88 | 4896 | -49.710 | 100% quoted, 16586 trades |
| 2026-11-16 | 0.11827 | 0.1590 / 8.1 | -71541.28 | -72016.10 | 3719 | -51.176 | 100% quoted, 15418 trades |
| 2026-11-17 | 0.12350 | 0.1558 / 7.4 | -62366.93 | -62687.36 | 4524 | -41.029 | 100% quoted, 26251 trades |
| 2026-11-18 | 0.12723 | 0.1631 / 8.0 | -91434.32 | -91601.15 | 7043 | -39.604 | 100% quoted, 26258 trades |
| 2026-11-19 | 0.12489 | 0.1634 / 8.0 | -112831.21 | -113103.60 | 6100 | -65.154 | 100% quoted, 26002 trades |
| 2026-11-20 | 0.12171 | 0.1766 / 7.8 | -244874.67 | -246342.50 | 12484 | -26.832 | 100% quoted, 32978 trades |
| 2026-11-23 | 0.12337 | 0.2090 / 6.6 | -47302.43 | -47119.67 | 3582 | -44.015 | 100% quoted, 24701 trades |
| 2026-11-24 | 0.12816 | 0.2235 / 7.1 | -107431.05 | -108357.62 | 4792 | -61.749 | 100% quoted, 15317 trades |
| 2026-11-25 | 0.13731 | 0.2122 / 6.6 | -139181.94 | -140070.11 | 3715 | -116.989 | 100% quoted, 19929 trades |
| 2026-11-26 | no IEX data |  |  |  |  |  |  |
| 2026-11-27 | 0.19502 | 0.2120 / 6.7 | -109909.88 | -110744.24 | 2285 | -142.188 | 100% quoted, 6651 trades |
| 2026-11-30 | 0.21683 | 0.1832 / 6.5 | -48589.86 | -49792.63 | 3881 | -37.674 | 100% quoted, 20903 trades |
| 2026-12-01 | 0.21223 | 0.1612 / 8.3 | -95975.23 | -96293.23 | 7827 | -30.113 | 100% quoted, 20486 trades |
| 2026-12-02 | 0.20776 | 0.1594 / 6.7 | -55517.43 | -56410.29 | 3415 | -40.778 | 100% quoted, 16428 trades |
| 2026-12-03 | 0.19975 | 0.1575 / 7.4 | -94752.41 | -94565.02 | 6141 | -39.451 | 100% quoted, 17565 trades |
| 2026-12-04 | 0.14485 | 0.1513 / 6.6 | -38714.77 | -39101.68 | 3761 | -40.641 | 100% quoted, 21404 trades |
| 2026-12-07 | 0.09491 | 0.1742 / 7.4 | -37176.97 | -37048.50 | 3484 | -24.419 | 100% quoted, 15450 trades |
| 2026-12-08 | 0.09663 | 0.1654 / 7.2 | -93719.76 | -94323.23 | 6348 | -24.602 | 100% quoted, 19155 trades |
| 2026-12-09 | 0.09383 | 0.1602 / 7.4 | -80369.31 | -80845.37 | 7300 | -24.358 | 100% quoted, 22126 trades |
| 2026-12-10 | 0.09271 | 0.1692 / 6.2 | -135430.90 | -134700.15 | 4564 | -49.746 | 100% quoted, 17035 trades |
| 2026-12-11 | 0.12208 | 0.1685 / 6.2 | -35605.03 | -35695.92 | 3640 | -19.358 | 100% quoted, 15204 trades |
| 2026-12-14 | 0.12124 | 0.1611 / 5.1 | -8365.17 | -8100.42 | 2806 | -30.528 | 100% quoted, 19771 trades |
| 2026-12-15 | 0.11760 | 0.1665 / 5.3 | 5960.28 | 6451.73 | 3647 | -28.243 | 100% quoted, 16174 trades |
| 2026-12-16 | 0.11336 | 0.1636 / 5.6 | -77454.74 | -77731.35 | 4846 | -39.724 | 100% quoted, 24005 trades |
