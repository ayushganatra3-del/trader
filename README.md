# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T03:05:05.000126+00:00 · 77523 ticks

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

Today: 2517 decisions in 504 calls, $0.0353 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T03:05 | 2 / 0 / 3 | cash |  |
| Breezy | 2026-11-29T03:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T03:05 | 2 / 3 / 0 | ETH-USD 72% |  |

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
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.34 | -1.77 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.17 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.61 | -7.38 | 1 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 1.35 | 0.51 | -5.25 | 159 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -0.62 | 0.04 | -14.79 | 69 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.15 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -6.19 | -4.33 | -8.09 | 22 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.99 | -2.06 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 14 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.80 | -18.20 | 84 | 19.0 | -17.41 | -6.13 | -17.45 | 79 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.45 | -4.59 | -24.19 | 679 |
| 26 | Volume breakout · 1h | breakout | 76.81 | -23.19 | 181 | 30.4 | -21.66 | -8.68 | -21.70 | 69 |
| 27 | Connors RSI(2) · 1h | reversion | 76.61 | -23.39 | 244 | 38.9 | -14.98 | -6.86 | -15.14 | 60 |
| 28 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -29.84 | -7.43 | -32.33 | 181 |
| 29 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.28 | -6.52 | -27.60 | 151 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -30.36 | -8.11 | -30.69 | 81 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -28.17 | -7.18 | -29.43 | 97 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.57 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -35.63 | -6.60 | -38.16 | 272 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Stochastic reversion · 1h | reversion | 68.71 | -31.29 | 419 | 40.6 | -29.76 | -2.98 | -42.39 | 423 |
| 39 | Hold BTC | benchmark | 68.69 | -31.31 | 3 | 0.0 | -28.99 | -5.14 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -36.20 | -6.92 | -39.36 | 210 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.95 | -7.87 | -31.73 | 211 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.20 | -3.63 | -63.62 | 38 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -38.49 | -9.58 | -39.35 | 214 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -35.10 | -9.81 | -35.98 | 110 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -32.68 | -8.56 | -35.82 | 183 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -39.24 | -9.76 | -40.95 | 162 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.80 | -8.56 | -41.39 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.45 | -36.55 | 529 | 33.8 | -34.40 | -5.20 | -38.87 | 190 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.70 | -8.18 | -40.89 | 198 |
| 50 | Heikin-Ashi · 1h | trend | 61.53 | -38.47 | 572 | 21.9 | -45.92 | -8.67 | -48.02 | 637 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.66 | -7.17 | -39.51 | 337 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -43.21 | -9.68 | -46.64 | 311 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.64 | -9.55 | -54.42 | 502 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -20.23 | -2.48 | -26.50 | 304 |
| 55 | CCI reversion · 1h | reversion | 53.65 | -46.35 | 469 | 38.6 | -49.26 | -7.72 | -55.11 | 493 |
| 56 | Bollinger reversion · 1h | reversion | 51.90 | -48.10 | 408 | 36.8 | -39.80 | -4.82 | -45.50 | 426 |
| 57 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -58.71 | -11.81 | -59.94 | 1177 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.01 | -9.22 | -59.35 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.56 | -8.84 | -59.48 | 587 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -41.38 | -99.03 | 5336 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.30 | -31.10 | -83.50 | 1405 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.75 | -42.10 | -93.82 | 2377 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.68 | -28.82 | -89.74 | 1858 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.62 | -33.67 | -90.95 | 2208 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.86 | -25.67 | -88.01 | 1910 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -45.40 | -98.03 | 3363 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.68 | -46.49 | -96.76 | 3351 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.71 | -33.11 | -92.71 | 2055 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.53 | -33.92 | -81.58 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -54.48 | -99.69 | 6240 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.36 | -35.22 | -92.45 | 2463 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.10 | -34.37 | -94.10 | 3104 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.81 | -61.82 | -99.81 | 6037 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.79 | -40.91 | -92.80 | 2231 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.82 | -18.20 | -50.51 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.43 | -22.53 | -77.76 | 1613 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.48 | -50.75 | -97.48 | 3199 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -55.77 | -99.04 | 5042 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.07 | -23.02 | -69.16 | 1207 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -43.61 | -94.33 | 2648 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.32 | -5.84 | -51.27 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.37 | -30.69 | -83.83 | 1643 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -66.05 | -99.73 | 6450 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.19 | -30.39 | -91.19 | 2454 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -82.78 | -20.05 | -82.78 | 1957 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.15 | -32.08 | -91.17 | 2143 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -46.61 | -98.11 | 3998 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.70 | -43.09 | -89.71 | 2181 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.47 | -28.03 | -67.47 | 777 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.76 | -25.15 | -72.36 | 1155 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -83.86 | -19.09 | -84.04 | 1823 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.95 | -47.46 | -97.95 | 4352 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.94 | -91.38 | -99.94 | 8240 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.00 | -5.87 | -52.60 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-11-29T00:15 | VWAP reversion · 1h | sell | DOGE-USD | 20.60 | -0.18 | target is flat |
| 2026-11-29T00:00 | VWAP reversion · 1h | buy | DOGE-USD | 20.78 | — | entry |
| 2026-11-29T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 3.42 | — | entry signal |
| 2026-11-28T23:55 | VWAP reversion · 1h | sell | DOGE-USD | 20.68 | -0.16 | target is flat |
| 2026-11-28T23:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.84 | — | entry |
| 2026-11-28T23:35 | VWAP reversion · 1h | sell | DOGE-USD | 20.73 | -0.13 | target is flat |
| 2026-11-28T23:15 | VWAP reversion · 1h | buy | DOGE-USD | 20.86 | — | entry |
| 2026-11-28T23:10 | VWAP reversion · 1h | sell | DOGE-USD | 20.78 | -0.10 | target is flat |
| 2026-11-28T23:05 | VWAP reversion · 1h | buy | DOGE-USD | 20.89 | — | entry |
| 2026-11-28T23:00 | Stochastic reversion · 1h | buy | XRP-USD | 3.47 | — | rebalance up |
| 2026-11-28T23:00 | Stochastic reversion · 1h | buy | SOL-USD | 10.24 | — | rebalance up |
| 2026-11-28T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 13.74 | -0.05 | exit signal |
| 2026-11-28T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 20.82 | -0.07 | target is flat |
| 2026-11-28T22:55 | Stochastic reversion · 1h | buy | SOL-USD | 3.43 | — | rebalance up |
| 2026-11-28T22:55 | Stochastic reversion · 1h | sell | DOGE-USD | 3.43 | -0.01 | rebalance down |
| 2026-11-28T22:25 | VWAP reversion · 1h | buy | DOGE-USD | 20.89 | — | entry |
| 2026-11-28T22:15 | VWAP reversion · 1h | sell | DOGE-USD | 20.78 | -0.12 | target is flat |
| 2026-11-28T22:10 | VWAP reversion · 1h | buy | DOGE-USD | 20.90 | — | entry |
| 2026-11-28T22:05 | VWAP reversion · 1h | sell | DOGE-USD | 20.84 | -0.07 | target is flat |
| 2026-11-28T21:55 | VWAP reversion · 1h | buy | DOGE-USD | 20.91 | — | entry |
| 2026-11-28T21:45 | VWAP reversion · 1h | sell | DOGE-USD | 20.80 | -0.14 | target is flat |
| 2026-11-28T21:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.94 | — | entry |
| 2026-11-28T21:30 | VWAP reversion · 1h | sell | DOGE-USD | 20.88 | -0.10 | target is flat |
| 2026-11-28T20:45 | VWAP reversion · 1h | buy | DOGE-USD | 20.98 | — | entry |
| 2026-11-28T20:45 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.06 | -0.12 | target is flat |
| 2026-11-28T20:40 | VWAP reversion · 1h | sell | DOGE-USD | 20.89 | -0.14 | target is flat |
| 2026-11-28T20:40 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.18 | — | entry |
| 2026-11-28T20:00 | VWAP reversion · 1h | buy | DOGE-USD | 21.03 | — | entry |
| 2026-11-28T20:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.11 | -0.10 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 03:05:05.000126+00:00 -> 2026-11-29 03:15:05.000126+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
