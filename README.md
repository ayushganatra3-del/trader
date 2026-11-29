# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T21:50:05.000135+00:00 · 78335 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.26 (-24.74%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.18 | -0.11 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 14697 decisions in 2940 calls, $0.2054 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T21:50 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-11-29T21:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T21:50 | 3 / 2 / 0 | ETH-USD 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | IWM | 1.85 | +0.91% | 4 |
| Connors RSI(2) | TNA | 1.75 | +0.78% | 6 |
| MACD zero-line | TNA | 1.53 | +5.79% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.62 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.61 | 16.61 | 0 | — | 15.04 | 5.29 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.12 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.19 | 6.19 | 0 | — | 4.92 | 1.62 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.54 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.45 | -1.54 | 225 | 31.6 | 0.05 | 0.11 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.34 | -1.77 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.17 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.61 | -7.38 | 2 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 2.73 | 0.94 | -4.98 | 151 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -1.59 | -0.17 | -14.79 | 66 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.15 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -4.75 | -3.45 | -6.94 | 18 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.99 | -2.06 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.32 | -2.71 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.32 | -5.93 | -17.38 | 81 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.45 | -4.59 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -29.28 | -7.28 | -30.91 | 181 |
| 27 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.30 | -23.70 | 181 | 30.4 | -21.58 | -9.17 | -21.69 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.79 | -24.21 | 251 | 38.6 | -14.62 | -6.67 | -14.82 | 60 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.22 | -6.48 | -27.03 | 153 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -28.91 | -7.70 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.15 | -27.85 | 121 | 14.9 | -27.94 | -7.12 | -28.95 | 97 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.52 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -36.25 | -6.76 | -38.19 | 280 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 68.73 | -31.27 | 3 | 0.0 | -29.09 | -5.13 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -37.20 | -7.09 | -40.13 | 217 |
| 40 | Stochastic reversion · 1h | reversion | 68.30 | -31.70 | 428 | 40.2 | -29.64 | -2.96 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.61 | -7.76 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.98 | -3.72 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.19 | -34.81 | 339 | 19.2 | -37.67 | -9.33 | -37.83 | 211 |
| 44 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -33.29 | -8.77 | -35.87 | 188 |
| 45 | EMA 20/50 cross · 1h | trend | 64.20 | -35.80 | 134 | 9.0 | -35.93 | -10.28 | -36.10 | 113 |
| 46 | Triple EMA stack · 1h | trend | 64.00 | -36.00 | 179 | 15.1 | -39.57 | -9.84 | -39.67 | 161 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.03 | -8.39 | -40.56 | 188 |
| 48 | MFI reversion · 1h | reversion | 63.28 | -36.72 | 531 | 33.7 | -32.68 | -4.82 | -38.90 | 195 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -36.58 | -7.90 | -39.62 | 199 |
| 50 | Heikin-Ashi · 1h | trend | 61.45 | -38.55 | 576 | 21.9 | -45.73 | -8.80 | -47.76 | 638 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -36.22 | -6.85 | -38.22 | 337 |
| 52 | EMA 9/21 cross · 1h | trend | 59.43 | -40.57 | 318 | 12.9 | -42.39 | -9.47 | -45.52 | 311 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.79 | -9.61 | -54.49 | 506 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -24.32 | -3.26 | -28.58 | 303 |
| 55 | CCI reversion · 1h | reversion | 53.51 | -46.49 | 477 | 38.4 | -49.70 | -7.84 | -55.11 | 495 |
| 56 | Bollinger reversion · 1h | reversion | 51.89 | -48.11 | 417 | 36.5 | -39.75 | -4.81 | -45.50 | 431 |
| 57 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -57.36 | -11.65 | -58.60 | 1174 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.80 | -9.23 | -59.11 | 684 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.09 | -9.00 | -59.48 | 589 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -41.84 | -98.99 | 5327 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.80 | -31.33 | -83.09 | 1398 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.58 | -42.49 | -93.59 | 2375 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.36 | -28.92 | -89.46 | 1850 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.39 | -34.04 | -90.60 | 2208 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.57 | -25.29 | -87.67 | 1902 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.98 | -46.26 | -98.01 | 3360 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.59 | -47.56 | -96.60 | 3355 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.82 | -33.89 | -92.82 | 2076 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.56 | -34.56 | -81.56 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -57.92 | -99.68 | 6226 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.19 | -35.25 | -92.32 | 2460 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.22 | -35.42 | -94.22 | 3106 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -65.24 | -99.79 | 6019 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.77 | -41.88 | -92.81 | 2227 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.11 | -18.80 | -50.20 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.46 | -22.84 | -77.81 | 1619 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.37 | -51.89 | -97.37 | 3193 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -58.74 | -99.03 | 5038 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.15 | -23.31 | -69.40 | 1213 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.22 | -44.25 | -94.29 | 2651 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.85 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.31 | -31.40 | -83.69 | 1649 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.73 | -99.72 | 6439 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.25 | -30.84 | -91.27 | 2451 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.40 | -20.66 | -83.62 | 1971 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.30 | -33.49 | -91.45 | 2140 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -49.27 | -98.12 | 3990 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.48 | -43.82 | -89.62 | 2185 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.25 | -28.29 | -67.26 | 782 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.06 | -25.35 | -71.48 | 1155 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.27 | -19.46 | -84.69 | 1833 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.94 | -49.80 | -97.95 | 4350 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -107.81 | -99.94 | 8224 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.42 | -6.00 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-29T21:45 | OBV trend · 1h | sell | BTC-USD | 10.79 | -0.15 | stop-loss |
| 2026-11-29T21:45 | EMA 20/50 cross · 1h | sell | BTC-USD | 7.92 | -0.17 | stop-loss |
| 2026-11-29T21:40 | OBV trend · 1h | sell | SOL-USD | 4.27 | -0.08 | stop-loss |
| 2026-11-29T21:40 | Triple EMA stack · 1h | sell | SOL-USD | 15.93 | -0.35 | stop-loss |
| 2026-11-29T21:40 | EMA 20/50 cross · 1h | sell | SOL-USD | 9.03 | -0.23 | stop-loss |
| 2026-11-29T21:35 | OBV trend · 1h | buy | SOL-USD | 1.92 | — | rebalance up |
| 2026-11-29T21:35 | OBV trend · 1h | buy | BTC-USD | 7.28 | — | rebalance up |
| 2026-11-29T21:35 | OBV trend · 1h | sell | DOGE-USD | 9.20 | -0.24 | stop-loss |
| 2026-11-29T21:35 | Ichimoku · 1h | sell | SOL-USD | 17.85 | -0.38 | stop-loss |
| 2026-11-29T21:35 | Ichimoku · 1h | sell | DOGE-USD | 17.84 | -0.39 | stop-loss |
| 2026-11-29T21:35 | Triple EMA stack · 1h | buy | SOL-USD | 3.36 | — | rebalance up |
| 2026-11-29T21:35 | Triple EMA stack · 1h | sell | DOGE-USD | 15.78 | -0.42 | stop-loss |
| 2026-11-29T21:35 | EMA 20/50 cross · 1h | sell | DOGE-USD | 10.54 | -0.28 | stop-loss |
| 2026-11-29T21:25 | Squeeze breakout · 1h | sell | SOL-USD | 20.21 | -0.24 | stop-loss |
| 2026-11-29T21:05 | Squeeze breakout · 1h | sell | DOGE-USD | 20.30 | -0.15 | stop-loss |
| 2026-11-29T21:05 | Squeeze breakout · 1h | sell | BTC-USD | 20.33 | -0.14 | stop-loss |
| 2026-11-29T21:00 | OBV trend · 1h | buy | BTC-USD | 3.66 | — | entry signal |
| 2026-11-29T21:00 | OBV trend · 1h | sell | DOGE-USD | 3.66 | -0.04 | rebalance down |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | XRP-USD | 2.91 | -0.02 | exit signal |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.23 | -0.01 | exit signal |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.24 | 0.01 | exit signal |
| 2026-11-29T21:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 8.10 | — | entry signal |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | SOL-USD | 18.23 | — | entry |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | DOGE-USD | 18.23 | — | entry |
| 2026-11-29T18:00 | OBV trend · 1h | buy | SOL-USD | 2.43 | — | entry signal |
| 2026-11-29T18:00 | Triple EMA stack · 1h | buy | SOL-USD | 12.93 | — | entry signal |
| 2026-11-29T18:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 9.26 | — | entry signal |
| 2026-11-29T17:00 | OBV trend · 1h | buy | DOGE-USD | 13.14 | — | entry signal |
| 2026-11-29T17:00 | Triple EMA stack · 1h | buy | DOGE-USD | 16.19 | — | entry signal |
| 2026-11-29T17:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 10.81 | — | entry signal |
| 2026-11-29T16:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 3.73 | — | entry signal |
| 2026-11-29T15:00 | CCI reversion · 1h | sell | ETH-USD | 4.48 | 0.03 | exit signal |
| 2026-11-29T15:00 | CCI reversion · 1h | sell | BTC-USD | 4.10 | -0.01 | exit signal |
| 2026-11-29T15:00 | Stochastic reversion · 1h | sell | BTC-USD | 17.05 | -0.03 | exit signal |
| 2026-11-29T15:00 | Squeeze breakout · 1h | buy | BTC-USD | 20.48 | — | entry signal |
| 2026-11-29T15:00 | Heikin-Ashi · 1h | buy | XRP-USD | 2.93 | — | entry signal |
| 2026-11-29T15:00 | Heikin-Ashi · 1h | buy | ETH-USD | 2.93 | — | entry signal |
| 2026-11-29T15:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 4.59 | — | entry signal |
| 2026-11-29T15:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 4.59 | — | entry signal |
| 2026-11-29T14:05 | Stochastic reversion · 1h | buy | BTC-USD | 17.08 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 21:50:05.000135+00:00 -> 2026-11-29 22:00:05.000135+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
