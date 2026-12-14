# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T16:12:05.000172+00:00 · 97496 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.89 (-25.11%)

Closed trades 336, win rate 38.4%, fees £8.46, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 30.10 | +0.24 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 20832 decisions in 2892 calls, $0.2730 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T16:12 | 1 / 15 / 14 | cash |  |
| Breezy | 2026-12-14T16:12 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-14T16:12 | 4 / 26 / 0 | ETHU 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.73 | 14.73 | 0 | — | 7.51 | 2.49 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.29 | 10.29 | 50 | 42.0 | 6.72 | 1.31 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 108.85 | 8.85 | 34 | 55.9 | 5.65 | 0.99 | -15.60 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.52 | 1.52 | 0 | — | -2.33 | -0.46 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.23 | -2.77 | 0 | — | -4.19 | -0.70 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.70 | -0.48 | -4.38 | 21 |
| 10 | Copy: Insider buying | copy | 95.74 | -4.26 | 80 | 46.2 | 1.11 | 0.36 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.80 | -4.88 | 1 |
| 12 | Hold SPY | benchmark | 94.80 | -5.20 | 0 | — | -8.91 | -2.16 | -11.39 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 214 | 32.2 | -8.74 | -7.80 | -9.05 | 47 |
| 14 | Agent (rotation) | meta | 91.22 | -8.78 | 339 | 32.4 | -5.91 | -1.61 | -8.94 | 249 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.66 | -9.35 | 0 | — | -11.65 | -2.33 | -14.83 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.66 | -10.34 | 54 | 24.1 | -12.72 | -1.73 | -24.71 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.82 | -3.75 | -14.15 | 1 |
| 19 | Opening range 30m | breakout | 86.17 | -13.83 | 597 | 35.0 | -1.30 | -0.27 | -10.11 | 493 |
| 20 | Trend pullback · 1h | trend | 85.27 | -14.73 | 132 | 22.0 | -8.23 | -6.54 | -9.44 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.32 | -14.98 | 59 |
| 23 | Agent (aggressive) | meta | 80.04 | -19.96 | 155 | 40.6 | -4.64 | -1.20 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.23 | -20.77 | 27 | 22.2 | -18.35 | -4.68 | -18.34 | 18 |
| 25 | Opening range 15m | breakout | 75.73 | -24.27 | 782 | 32.6 | -13.88 | -3.59 | -17.13 | 653 |
| 26 | VWAP reversion · 1h | reversion | 75.31 | -24.69 | 225 | 40.4 | -21.58 | -3.74 | -23.97 | 143 |
| 27 | Agent | meta | 74.89 | -25.11 | 336 | 38.4 | -20.44 | -4.27 | -23.45 | 213 |
| 28 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 292 | 39.4 | -16.51 | -6.59 | -17.34 | 78 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.35 | -27.65 | 3 | 0.0 | -19.40 | -2.12 | -28.12 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.61 | -28.39 | 235 | 33.6 | -19.11 | -8.38 | -19.40 | 54 |
| 31 | Parabolic SAR · 1h | trend | 69.87 | -30.13 | 284 | 28.9 | -29.15 | -6.11 | -29.99 | 195 |
| 32 | Max aggression: 5-day momentum | meta | 68.09 | -31.91 | 33 | 36.4 | -61.48 | -3.03 | -67.33 | 24 |
| 33 | Keltner breakout · 1h | breakout | 68.00 | -32.00 | 181 | 24.3 | -29.06 | -6.65 | -29.83 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.53 | -6.66 | -27.68 | 99 |
| 35 | Donchian 55/20 · 1h | breakout | 67.28 | -32.72 | 120 | 13.3 | -32.33 | -8.06 | -32.60 | 80 |
| 36 | ADX DI cross · 1h | trend | 66.67 | -33.33 | 339 | 20.6 | -40.37 | -6.76 | -42.50 | 304 |
| 37 | Daily: Momentum burst | daily | 64.28 | -35.72 | 39 | 15.4 | -37.66 | -5.12 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.84 | -37.16 | 270 | 21.5 | -37.78 | -6.44 | -38.31 | 209 |
| 39 | Max aggression: 1-day momentum | meta | 62.08 | -37.92 | 42 | 26.2 | -61.18 | -3.89 | -61.61 | 35 |
| 40 | Stochastic reversion · 1h | reversion | 61.35 | -38.65 | 536 | 37.1 | -35.10 | -3.49 | -38.41 | 428 |
| 41 | Bollinger breakout · 1h | breakout | 61.21 | -38.79 | 264 | 24.2 | -36.28 | -8.92 | -36.95 | 195 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.76 | -7.13 | -31.98 | 188 |
| 43 | Hold BTC | benchmark | 60.14 | -39.86 | 7 | 14.3 | -43.48 | -4.90 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 60.01 | -39.99 | 250 | 16.8 | -38.83 | -7.93 | -39.06 | 177 |
| 45 | EMA 20/50 cross · 1h | trend | 59.42 | -40.58 | 171 | 9.4 | -34.07 | -8.12 | -34.34 | 111 |
| 46 | Donchian 20/10 · 1h | breakout | 58.88 | -41.12 | 236 | 19.5 | -38.05 | -7.39 | -38.37 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 57.66 | -42.34 | 713 | 24.8 | -42.63 | -7.20 | -43.34 | 613 |
| 48 | Triple EMA stack · 1h | trend | 55.77 | -44.23 | 225 | 13.8 | -37.24 | -8.29 | -37.35 | 149 |
| 49 | OBV trend · 1h | momentum | 54.92 | -45.08 | 431 | 18.8 | -43.77 | -9.76 | -44.00 | 208 |
| 50 | ROC + volume · 1h | momentum | 54.77 | -45.23 | 567 | 26.8 | -39.26 | -6.93 | -39.80 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.95 | -46.05 | 378 | 13.5 | -40.30 | -8.01 | -40.76 | 287 |
| 52 | MFI reversion · 1h | reversion | 52.42 | -47.58 | 678 | 33.0 | -38.44 | -5.50 | -41.98 | 191 |
| 53 | MACD cross · 1h | trend | 51.68 | -48.32 | 618 | 22.3 | -53.38 | -8.25 | -53.95 | 494 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.93 | -9.24 | -59.83 | 679 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.34 | -9.51 | -58.26 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.30 | -99.15 | 5436 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.27 | -29.49 | -84.30 | 1400 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.37 | -41.10 | -93.38 | 2303 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.88 | -26.46 | -90.91 | 1847 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.03 | -30.02 | -90.05 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.44 | -23.78 | -84.49 | 1731 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -42.45 | -97.94 | 3315 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -41.61 | -96.07 | 3204 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.40 | -31.52 | -92.47 | 2119 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.44 | -29.00 | -79.44 | 1497 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.03 | -99.73 | 6240 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.94 | -32.18 | -92.98 | 2433 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.31 | -32.15 | -93.31 | 2936 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.99 | -99.79 | 5854 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.68 | -36.55 | -92.70 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.35 | -19.15 | -51.35 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.84 | -23.53 | -82.86 | 1769 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.04 | -11.20 | -59.68 | 1158 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -46.44 | -96.82 | 3033 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.57 | -3.18 | -38.61 | 229 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.68 | -6.88 | -48.01 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.23 | -99.17 | 5080 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.08 | -21.50 | -71.10 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.46 | -37.38 | -94.48 | 2627 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.21 | -4.38 | -40.26 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.59 | -4.16 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.94 | -28.49 | -82.94 | 1553 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.64 | -99.74 | 6377 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.67 | -28.88 | -92.67 | 2517 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.64 | -20.90 | -85.68 | 2035 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.87 | -28.86 | -91.87 | 2122 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.31 | -45.63 | -98.31 | 4021 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.73 | -40.69 | -90.74 | 2193 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.24 | -28.06 | -67.24 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.99 | -19.64 | -67.04 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.00 | -16.32 | -86.03 | 1859 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.30 | -98.23 | 4406 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.27 | -99.92 | 7915 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.56 | -5.22 | -45.35 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T16:10 | Opening range 30m | buy | ETHU | 21.54 | — | entry signal |
| 2026-12-14T16:10 | Opening range 15m | buy | ETHU | 18.92 | — | entry signal |
| 2026-12-14T16:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 110.29 | -0.68 | target is flat |
| 2026-12-14T16:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.79 | — | entry signal |
| 2026-12-14T16:00 | Opening range 30m | sell | AMD | 21.24 | -0.48 | stop-loss |
| 2026-12-14T15:55 | Agent (rotation) | sell | LABU | 7.62 | 0.01 | selected signal exited |
| 2026-12-14T15:55 | Agent (rotation) | sell | ETHU | 7.54 | -0.07 | selected signal exited |
| 2026-12-14T15:55 | Opening range 30m | sell | ETHU | 21.52 | -0.20 | exit signal |
| 2026-12-14T15:55 | Opening range 15m | buy | BITX | 9.45 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | buy | AMZN | 9.32 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | buy | AMD | 9.35 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | sell | TECL | 9.42 | -0.21 | stop-loss |
| 2026-12-14T15:55 | Opening range 15m | sell | SOXL | 9.34 | -0.29 | stop-loss |
| 2026-12-14T15:55 | Opening range 15m | sell | ETHU | 12.58 | -0.11 | exit signal |
| 2026-12-14T15:55 | Gap and go | sell | LABU | 25.57 | 0.04 | exit signal |
| 2026-12-14T15:55 | Gap and go | sell | ETHU | 25.45 | -0.24 | stop-loss |
| 2026-12-14T15:50 | Agent (rotation) | buy | LABU | 7.61 | — | entry |
| 2026-12-14T15:50 | Opening range 15m | buy | ETHU | 4.52 | — | rebalance up |
| 2026-12-14T15:50 | Opening range 15m | sell | UPRO | 9.52 | -0.11 | stop-loss |
| 2026-12-14T15:50 | Opening range 15m | sell | SPY | 9.59 | -0.03 | stop-loss |
| 2026-12-14T15:50 | Gap and go | buy | LABU | 25.53 | — | entry signal |
| 2026-12-14T15:40 | Agent (rotation) | sell | LABU | 7.54 | -0.08 | selected signal exited |
| 2026-12-14T15:40 | Gap and go | sell | LABU | 25.37 | -0.26 | exit signal |
| 2026-12-14T15:35 | Agent (rotation) | buy | LABU | 7.61 | — | entry |
| 2026-12-14T15:35 | Gap and go | buy | LABU | 25.63 | — | entry signal |
| 2026-12-14T15:30 | Agent (rotation) | sell | TSLA | 7.59 | -0.03 | selected signal exited |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | XRP-USD | 2.63 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | ETH-USD | 3.24 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | DOGE-USD | 3.24 | — | entry |
| 2026-12-14T15:30 | Stochastic reversion · 1h | buy | AAPL | 3.24 | — | entry signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | TQQQ | 3.04 | 0.20 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | SOXL | 3.23 | 0.34 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | QQQ | 2.96 | 0.07 | exit signal |
| 2026-12-14T15:30 | Stochastic reversion · 1h | sell | AMD | 3.06 | 0.17 | exit signal |
| 2026-12-14T15:30 | Volume breakout · 1h | buy | TSLA | 17.93 | — | entry signal |
| 2026-12-14T15:30 | Bollinger breakout · 1h | buy | TSLA | 15.33 | — | entry signal |
| 2026-12-14T15:30 | Donchian 20/10 · 1h | buy | TSLA | 14.74 | — | entry signal |
| 2026-12-14T15:30 | Donchian 20/10 · 1h | sell | SQQQ | 15.32 | 0.40 | exit signal |
| 2026-12-14T15:30 | OBV trend · 1h | buy | PLTR | 13.78 | — | entry signal |
| 2026-12-14T15:30 | OBV trend · 1h | sell | SQQQ | 13.67 | -0.17 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 16:12:05.000172+00:00 -> 2026-12-14 16:22:05.000172+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
