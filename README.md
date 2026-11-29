# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T10:35:05.000204+00:00 · 77903 ticks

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
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, WWB 12%, COHR 12%, PEPG 12%, KNOP 12%, BORR 12%, ANAB 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 8217 decisions in 1644 calls, $0.1149 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T10:35 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-11-29T10:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T10:35 | 1 / 4 / 0 | cash |  |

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
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.19 | 6.19 | 0 | — | 4.92 | 1.62 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.54 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.45 | -1.54 | 225 | 31.6 | 0.12 | 0.13 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.31 | -1.74 | -6.24 | 25 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.17 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.61 | -7.38 | 1 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 1.35 | 0.51 | -5.25 | 159 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -1.59 | -0.17 | -14.79 | 66 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.15 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -5.28 | -3.83 | -7.16 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.93 | -2.04 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 14 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.32 | -2.71 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.80 | -18.20 | 84 | 19.0 | -17.01 | -6.08 | -17.05 | 79 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.41 | -4.56 | -24.20 | 679 |
| 26 | Volume breakout · 1h | breakout | 76.81 | -23.19 | 181 | 30.4 | -21.66 | -8.68 | -21.70 | 69 |
| 27 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -29.95 | -7.46 | -31.85 | 180 |
| 28 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 29 | Connors RSI(2) · 1h | reversion | 75.82 | -24.18 | 248 | 38.3 | -15.41 | -7.07 | -15.41 | 61 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.28 | -6.52 | -27.60 | 151 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -28.91 | -7.70 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -27.00 | -6.85 | -28.42 | 94 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.57 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -35.75 | -6.63 | -38.15 | 273 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -36.20 | -6.92 | -39.36 | 210 |
| 39 | Stochastic reversion · 1h | reversion | 68.26 | -31.74 | 421 | 40.4 | -30.21 | -3.04 | -42.39 | 424 |
| 40 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.95 | -7.87 | -31.73 | 211 |
| 41 | Hold BTC | benchmark | 67.55 | -32.45 | 3 | 0.0 | -29.94 | -5.40 | -36.10 | 1 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.20 | -3.63 | -63.62 | 38 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -38.46 | -9.57 | -39.39 | 214 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -34.30 | -9.65 | -34.79 | 106 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -32.73 | -8.58 | -35.87 | 183 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -39.44 | -9.80 | -40.16 | 162 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.71 | -8.53 | -41.01 | 186 |
| 48 | MFI reversion · 1h | reversion | 63.28 | -36.72 | 531 | 33.7 | -34.53 | -5.23 | -38.87 | 191 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.61 | -8.14 | -40.81 | 198 |
| 50 | Heikin-Ashi · 1h | trend | 61.51 | -38.49 | 573 | 21.8 | -45.26 | -8.68 | -47.97 | 635 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.89 | -7.26 | -39.57 | 337 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -42.97 | -9.62 | -46.17 | 310 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.82 | -9.61 | -54.42 | 502 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -20.80 | -2.67 | -27.63 | 301 |
| 55 | CCI reversion · 1h | reversion | 53.45 | -46.55 | 474 | 38.2 | -49.84 | -7.88 | -55.11 | 490 |
| 56 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -57.80 | -11.93 | -59.52 | 1177 |
| 57 | Bollinger reversion · 1h | reversion | 51.66 | -48.34 | 412 | 36.4 | -40.08 | -4.87 | -45.50 | 426 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.96 | -9.25 | -59.13 | 687 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.81 | -8.92 | -59.48 | 588 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -41.66 | -99.02 | 5338 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.34 | -31.60 | -83.35 | 1403 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.77 | -42.72 | -93.78 | 2378 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.63 | -29.07 | -89.65 | 1854 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.61 | -33.85 | -90.81 | 2210 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.78 | -25.62 | -87.91 | 1909 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.03 | -46.37 | -98.04 | 3365 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.69 | -47.01 | -96.72 | 3358 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -33.20 | -92.73 | 2060 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.56 | -34.27 | -81.57 | 1527 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -56.68 | -99.69 | 6238 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.48 | -35.41 | -92.48 | 2468 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.07 | -35.09 | -94.07 | 3103 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.80 | -64.97 | -99.80 | 6029 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.81 | -41.52 | -92.85 | 2230 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.96 | -18.74 | -50.48 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.47 | -22.59 | -77.85 | 1612 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.42 | -51.28 | -97.42 | 3190 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -58.09 | -99.03 | 5043 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.16 | -23.33 | -69.33 | 1211 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.33 | -43.93 | -94.34 | 2651 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.43 | -5.87 | -51.27 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.44 | -30.83 | -83.85 | 1646 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -69.25 | -99.73 | 6453 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.38 | -31.25 | -91.41 | 2461 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.22 | -20.64 | -83.44 | 1969 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.14 | -32.86 | -91.26 | 2147 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.14 | -48.76 | -98.14 | 3998 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.64 | -43.71 | -89.65 | 2180 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.93 | -27.75 | -66.93 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.67 | -25.32 | -71.94 | 1154 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.42 | -19.52 | -84.61 | 1835 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -48.89 | -97.97 | 4358 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.94 | -100.30 | -99.94 | 8231 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.61 | -6.04 | -52.60 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-29T10:30 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.84 | -0.15 | target is flat |
| 2026-11-29T09:50 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.99 | — | entry |
| 2026-11-29T09:45 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.90 | -0.13 | target is flat |
| 2026-11-29T09:40 | CCI reversion · 1h | sell | DOGE-USD | 4.04 | -0.09 | stop-loss |
| 2026-11-29T09:40 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.02 | — | entry |
| 2026-11-29T09:35 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.91 | -0.15 | target is flat |
| 2026-11-29T09:00 | Stochastic reversion · 1h | buy | XRP-USD | 17.10 | — | entry signal |
| 2026-11-29T09:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.06 | — | entry signal |
| 2026-11-29T08:55 | MFI reversion · 1h | sell | SOL-USD | 5.37 | -0.11 | stop-loss |
| 2026-11-29T08:25 | CCI reversion · 1h | sell | XRP-USD | 4.39 | -0.07 | stop-loss |
| 2026-11-29T08:25 | Stochastic reversion · 1h | sell | XRP-USD | 16.83 | -0.42 | stop-loss |
| 2026-11-29T08:25 | Bollinger reversion · 1h | sell | XRP-USD | 12.76 | -0.27 | stop-loss |
| 2026-11-29T08:25 | Connors RSI(2) · 1h | sell | XRP-USD | 18.79 | -0.37 | stop-loss |
| 2026-11-29T08:01 | Heikin-Ashi · 1h | sell | BTC-USD | 3.39 | -0.03 | exit signal |
| 2026-11-29T07:55 | MFI reversion · 1h | buy | SOL-USD | 5.48 | — | entry |
| 2026-11-29T07:55 | MFI reversion · 1h | sell | XRP-USD | 5.48 | -0.14 | stop-loss |
| 2026-11-29T07:00 | CCI reversion · 1h | buy | XRP-USD | 4.47 | — | entry |
| 2026-11-29T07:00 | CCI reversion · 1h | sell | SOL-USD | 4.10 | -0.03 | exit signal |
| 2026-11-29T07:00 | Heikin-Ashi · 1h | buy | BTC-USD | 3.42 | — | entry signal |
| 2026-11-29T06:00 | CCI reversion · 1h | buy | SOL-USD | 4.13 | — | entry |
| 2026-11-29T06:00 | CCI reversion · 1h | buy | DOGE-USD | 4.13 | — | entry |
| 2026-11-29T06:00 | CCI reversion · 1h | sell | ETH-USD | 4.29 | -0.08 | exit signal |
| 2026-11-29T06:00 | CCI reversion · 1h | sell | BTC-USD | 4.43 | -0.05 | exit signal |
| 2026-11-29T06:00 | Stochastic reversion · 1h | sell | SOL-USD | 17.20 | -0.03 | exit signal |
| 2026-11-29T06:00 | Bollinger reversion · 1h | buy | XRP-USD | 10.12 | — | rebalance up |
| 2026-11-29T06:00 | Bollinger reversion · 1h | sell | SOL-USD | 10.33 | -0.07 | exit signal |
| 2026-11-29T06:00 | Bollinger reversion · 1h | sell | ETH-USD | 12.85 | -0.22 | exit signal |
| 2026-11-29T06:00 | Bollinger reversion · 1h | sell | BTC-USD | 12.89 | -0.18 | exit signal |
| 2026-11-29T04:00 | Connors RSI(2) · 1h | buy | XRP-USD | 19.15 | — | entry signal |
| 2026-11-29T02:00 | VWAP reversion · 1h | sell | XRP-USD | 20.98 | -0.19 | exit signal |
| 2026-11-29T02:00 | VWAP reversion · 1h | sell | SOL-USD | 20.99 | -0.16 | exit signal |
| 2026-11-29T01:56 | VWAP reversion · 1h | sell | DOGE-USD | 20.48 | -0.13 | target is flat |
| 2026-11-29T01:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.61 | — | entry |
| 2026-11-29T01:35 | VWAP reversion · 1h | sell | DOGE-USD | 20.53 | -0.11 | target is flat |
| 2026-11-29T01:30 | VWAP reversion · 1h | buy | DOGE-USD | 20.64 | — | entry |
| 2026-11-29T01:25 | VWAP reversion · 1h | sell | DOGE-USD | 20.51 | -0.16 | target is flat |
| 2026-11-29T01:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.38 | -0.04 | exit signal |
| 2026-11-29T00:35 | VWAP reversion · 1h | buy | DOGE-USD | 20.67 | — | entry |
| 2026-11-29T00:30 | VWAP reversion · 1h | sell | DOGE-USD | 20.57 | -0.13 | target is flat |
| 2026-11-29T00:25 | VWAP reversion · 1h | buy | DOGE-USD | 20.71 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 10:35:05.000204+00:00 -> 2026-11-29 10:45:05.000204+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
