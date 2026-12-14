# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T07:55:05.000148+00:00 · 97005 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 7095 decisions in 1419 calls, $0.0991 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T07:55 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-14T07:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T07:55 | 1 / 4 / 0 | ETH-USD 60% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.99 | 13.99 | 0 | — | 8.45 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.62 | 1.62 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.84 | -3.16 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.04 | -5.96 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.32 | -7.67 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.47 | -7.88 | -8.88 | 51 |
| 14 | Agent (rotation) | meta | 90.35 | -9.65 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.90 | -10.10 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.72 | -6.40 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.15 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.37 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.85 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.46 | -4.30 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.93 | -27.07 | 291 | 39.5 | -16.75 | -6.70 | -17.82 | 79 |
| 29 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Parabolic SAR · 1h | trend | 71.23 | -28.77 | 280 | 29.3 | -27.19 | -5.68 | -28.34 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.94 | -29.06 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.32 | -30.68 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.19 | -31.81 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.79 | -32.21 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.17 | -32.83 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.81 | -35.19 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.49 | -36.51 | 269 | 21.6 | -38.14 | -6.33 | -39.00 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.35 | -36.65 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.39 | -38.61 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.67 | -39.33 | 249 | 16.5 | -40.58 | -8.16 | -40.83 | 188 |
| 42 | MACD zero-line · 1h | trend | 60.53 | -39.47 | 245 | 21.6 | -32.03 | -7.32 | -32.29 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 60.21 | -39.78 | 531 | 36.7 | -38.54 | -3.97 | -40.01 | 442 |
| 44 | Hold BTC | benchmark | 60.21 | -39.79 | 7 | 14.3 | -43.46 | -4.90 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.97 | -40.03 | 169 | 9.5 | -36.94 | -9.08 | -37.73 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 59.54 | -40.46 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.17 | -42.83 | 711 | 24.8 | -42.90 | -7.23 | -43.53 | 615 |
| 48 | Triple EMA stack · 1h | trend | 56.24 | -43.76 | 223 | 13.9 | -39.80 | -9.06 | -39.91 | 153 |
| 49 | OBV trend · 1h | momentum | 55.66 | -44.34 | 427 | 19.0 | -43.82 | -10.01 | -43.97 | 218 |
| 50 | ROC + volume · 1h | momentum | 55.33 | -44.67 | 567 | 26.8 | -40.75 | -7.20 | -41.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 55.17 | -44.83 | 374 | 13.6 | -39.66 | -7.95 | -39.75 | 290 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -41.43 | -5.93 | -43.26 | 191 |
| 53 | MACD cross · 1h | trend | 51.32 | -48.68 | 615 | 22.4 | -53.66 | -8.22 | -53.69 | 510 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.48 | -9.80 | -61.83 | 688 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.63 | -9.11 | -56.95 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.17 | -39.62 | -99.17 | 5494 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.44 | -30.15 | -84.47 | 1413 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.50 | -41.96 | -93.52 | 2327 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.88 | -26.52 | -90.90 | 1866 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.99 | -30.46 | -90.00 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.47 | -23.98 | -84.48 | 1741 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -42.66 | -97.95 | 3364 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.21 | -42.85 | -96.22 | 3239 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.31 | -31.21 | -92.37 | 2156 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -29.87 | -79.55 | 1514 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.56 | -99.74 | 6305 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.99 | -32.23 | -92.99 | 2447 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -32.61 | -93.42 | 2958 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.56 | -99.79 | 5948 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.70 | -36.85 | -92.71 | 2155 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.83 | -18.57 | -51.39 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.89 | -23.68 | -82.89 | 1778 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.50 | -11.36 | -59.54 | 1160 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.90 | -47.99 | -96.90 | 3075 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.33 | -4.43 | -47.71 | 229 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.25 | -7.31 | -50.06 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.04 | -99.18 | 5135 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.07 | -21.75 | -71.08 | 1214 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.50 | -37.54 | -94.50 | 2654 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.52 | -4.29 | -44.59 | 259 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.53 | -4.61 | -42.24 | 433 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.99 | -29.09 | -83.00 | 1562 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.28 | -99.75 | 6467 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -28.61 | -92.58 | 2536 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.56 | -20.71 | -85.61 | 2047 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.06 | -28.96 | -92.07 | 2146 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.60 | -98.33 | 4069 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.83 | -40.73 | -90.85 | 2225 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.08 | -27.94 | -67.10 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.29 | -19.80 | -67.29 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.86 | -16.18 | -86.17 | 1864 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.15 | -98.24 | 4447 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.85 | -99.92 | 8005 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.91 | -5.46 | -45.82 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T07:00 | OBV trend · 1h | buy | ETH-USD | 11.15 | — | entry signal |
| 2026-12-14T07:00 | OBV trend · 1h | sell | DOGE-USD | 2.91 | -0.01 | rebalance down |
| 2026-12-14T07:00 | MACD cross · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-14T07:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-14T06:30 | Parabolic SAR · 1h | buy | SOL-USD | 3.56 | — | entry |
| 2026-12-14T06:30 | Parabolic SAR · 1h | sell | ETH-USD | 3.56 | -0.02 | rebalance down |
| 2026-12-14T06:00 | OBV trend · 1h | buy | XRP-USD | 13.95 | — | entry signal |
| 2026-12-14T06:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.90 | — | entry signal |
| 2026-12-14T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.15 | — | entry signal |
| 2026-12-14T06:00 | MACD cross · 1h | buy | DOGE-USD | 4.28 | — | entry signal |
| 2026-12-14T06:00 | Triple EMA stack · 1h | buy | DOGE-USD | 14.09 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 7.10 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 11.06 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.79 | -0.01 | rebalance down |
| 2026-12-14T05:00 | MACD cross · 1h | buy | SOL-USD | 4.67 | — | entry signal |
| 2026-12-14T04:00 | OBV trend · 1h | sell | XRP-USD | 13.83 | -0.17 | exit signal |
| 2026-12-14T03:01 | Connors RSI(2) · 1h | sell | BTC-USD | 18.20 | -0.07 | exit signal |
| 2026-12-14T03:01 | OBV trend · 1h | buy | XRP-USD | 14.00 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | XRP-USD | 17.49 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | ETH-USD | 17.89 | — | entry signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.02 | -0.06 | stop-loss |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | ETH-USD | 13.98 | -0.18 | exit signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | DOGE-USD | 12.06 | -0.20 | exit signal |
| 2026-12-14T02:00 | ROC + volume · 1h | sell | XRP-USD | 13.68 | -0.20 | exit signal |
| 2026-12-14T02:00 | Ichimoku · 1h | sell | XRP-USD | 16.70 | -0.30 | exit signal |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | XRP-USD | 17.72 | -0.35 | stop-loss |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | SOL-USD | 17.65 | -0.42 | stop-loss |
| 2026-12-14T02:00 | Supertrend · 1h | buy | XRP-USD | 10.23 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | buy | SOL-USD | 5.34 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | sell | ETH-USD | 8.57 | -0.22 | exit signal |
| 2026-12-14T02:00 | Supertrend · 1h | sell | BTC-USD | 8.88 | -0.19 | exit signal |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 2.31 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 7.46 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 9.77 | -0.21 | stop-loss |
| 2026-12-14T02:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 13.72 | -0.15 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | XRP-USD | 18.22 | -0.05 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.23 | -0.04 | exit signal |
| 2026-12-14T01:00 | Parabolic SAR · 1h | buy | DOGE-USD | 17.24 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | XRP-USD | 18.27 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.27 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 07:55:05.000148+00:00 -> 2026-12-14 08:05:05.000148+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
