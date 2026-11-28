# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-28T19:05:05.000180+00:00 · 77096 ticks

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

Today: 15285 decisions in 3060 calls, $0.2137 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-28T19:05 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-11-28T19:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-28T19:05 | 1 / 4 / 0 | ETH-USD 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Triple EMA stack | AMD | 1.76 | +10.39% | 4 |
| Connors RSI(2) | TNA | 1.75 | +0.78% | 6 |
| EMA 20/50 cross | TECL | 1.74 | +5.81% | 3 |
| EMA 20/50 cross | TQQQ | 1.64 | +4.16% | 4 |
| Opening range 30m | AMD | 1.64 | +5.77% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.62 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.61 | 16.61 | 0 | — | 15.04 | 5.08 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.12 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.19 | 6.19 | 0 | — | 4.92 | 1.36 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.33 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.45 | -1.54 | 225 | 31.6 | 0.12 | 0.13 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.34 | -1.77 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.22 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.86 | -7.38 | 1 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 1.35 | 0.51 | -5.25 | 159 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -0.62 | 0.04 | -14.79 | 69 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.18 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -5.97 | -4.24 | -8.09 | 22 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.99 | -2.38 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.94 | -20.94 | 1 |
| 21 | VWAP reversion · 1h | reversion | 84.52 | -15.48 | 174 | 44.8 | -13.08 | -2.39 | -20.49 | 153 |
| 22 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.35 | -19.56 | 14 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 24 | Squeeze breakout · 1h | breakout | 81.80 | -18.20 | 84 | 19.0 | -17.01 | -6.08 | -17.05 | 79 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.45 | -4.82 | -24.19 | 679 |
| 26 | Connors RSI(2) · 1h | reversion | 77.17 | -22.83 | 239 | 39.7 | -15.10 | -6.90 | -15.31 | 61 |
| 27 | Volume breakout · 1h | breakout | 76.81 | -23.19 | 181 | 30.4 | -21.66 | -8.68 | -21.70 | 69 |
| 28 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -30.11 | -7.49 | -32.36 | 181 |
| 29 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -12.96 | -3.66 | -14.18 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.64 | -6.02 | -26.73 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.29 | -6.52 | -27.60 | 151 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -30.32 | -8.10 | -30.69 | 81 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -28.33 | -7.21 | -29.43 | 98 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.57 | -4.30 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -37.53 | -6.99 | -40.37 | 279 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.60 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 68.79 | -31.21 | 3 | 0.0 | -30.11 | -5.31 | -36.10 | 1 |
| 39 | Stochastic reversion · 1h | reversion | 68.72 | -31.28 | 418 | 40.7 | -29.76 | -2.98 | -42.39 | 423 |
| 40 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -36.20 | -6.92 | -39.36 | 210 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.95 | -7.87 | -31.73 | 211 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.20 | -3.63 | -63.62 | 38 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -38.53 | -9.59 | -38.53 | 211 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -36.78 | -10.35 | -36.81 | 114 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -34.85 | -9.09 | -37.43 | 189 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -39.97 | -9.92 | -40.68 | 161 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.97 | -8.58 | -41.49 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.45 | -36.55 | 529 | 33.8 | -33.76 | -5.04 | -38.87 | 192 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.68 | -8.15 | -40.87 | 198 |
| 50 | Heikin-Ashi · 1h | trend | 61.58 | -38.42 | 571 | 21.9 | -46.96 | -9.06 | -49.05 | 640 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.86 | -7.22 | -39.67 | 338 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -43.48 | -9.74 | -46.74 | 311 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -51.18 | -9.73 | -55.25 | 504 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -22.38 | -2.77 | -30.36 | 305 |
| 55 | CCI reversion · 1h | reversion | 53.67 | -46.34 | 469 | 38.6 | -49.26 | -7.71 | -55.11 | 493 |
| 56 | Bollinger reversion · 1h | reversion | 51.93 | -48.07 | 408 | 36.8 | -39.76 | -4.81 | -45.50 | 426 |
| 57 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -59.03 | -12.17 | -60.35 | 1179 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.45 | -9.08 | -59.27 | 683 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.64 | -8.87 | -59.48 | 593 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -43.46 | -99.06 | 5328 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.21 | -31.44 | -83.22 | 1399 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.72 | -43.53 | -93.75 | 2368 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.72 | -29.80 | -89.75 | 1853 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.73 | -35.04 | -90.99 | 2203 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -88.04 | -26.19 | -88.19 | 1916 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.03 | -47.03 | -98.03 | 3363 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.73 | -49.63 | -96.79 | 3351 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.84 | -33.68 | -92.84 | 2068 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.35 | -34.51 | -81.50 | 1518 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -57.32 | -99.70 | 6252 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.50 | -36.70 | -92.50 | 2460 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.18 | -35.43 | -94.21 | 3116 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.81 | -66.99 | -99.81 | 6032 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.77 | -42.37 | -92.77 | 2227 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.71 | -18.60 | -50.47 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.31 | -22.83 | -77.57 | 1610 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.48 | -54.20 | -97.48 | 3194 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -59.71 | -99.11 | 5067 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.80 | -22.97 | -69.21 | 1201 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.35 | -45.13 | -94.35 | 2642 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.32 | -5.84 | -51.27 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.64 | -32.22 | -84.11 | 1646 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -71.37 | -99.75 | 6467 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.59 | -31.55 | -91.59 | 2465 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.01 | -20.37 | -83.04 | 1964 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.31 | -33.29 | -91.31 | 2142 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.15 | -48.83 | -98.15 | 4008 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.72 | -44.79 | -89.72 | 2177 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.76 | -28.91 | -67.76 | 780 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.93 | -25.97 | -72.38 | 1155 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.72 | -19.49 | -84.77 | 1842 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.04 | -50.31 | -98.04 | 4368 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.94 | -107.73 | -99.94 | 8243 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.94 | -6.08 | -52.60 | 301 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-28T19:05 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.31 | — | entry |
| 2026-11-28T18:50 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.22 | -0.12 | target is flat |
| 2026-11-28T18:45 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.34 | — | entry |
| 2026-11-28T18:35 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.26 | -0.10 | target is flat |
| 2026-11-28T18:30 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.36 | — | entry |
| 2026-11-28T18:15 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.29 | -0.10 | target is flat |
| 2026-11-28T18:10 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.39 | — | entry |
| 2026-11-28T16:45 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.32 | -0.09 | target is flat |
| 2026-11-28T16:40 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.41 | — | entry |
| 2026-11-28T16:25 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.31 | -0.14 | target is flat |
| 2026-11-28T16:20 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.44 | — | entry |
| 2026-11-28T16:00 | Connors RSI(2) · 1h | sell | SOL-USD | 19.38 | -0.25 | exit signal |
| 2026-11-28T15:50 | Stochastic reversion · 1h | buy | SOL-USD | 3.56 | — | entry |
| 2026-11-28T15:50 | Stochastic reversion · 1h | sell | XRP-USD | 3.44 | -0.01 | rebalance down |
| 2026-11-28T15:50 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.40 | -0.06 | target is flat |
| 2026-11-28T15:45 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.46 | — | entry |
| 2026-11-28T15:00 | VWAP reversion · 1h | buy | SOL-USD | 21.15 | — | entry signal |
| 2026-11-28T15:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.43 | -0.20 | exit signal |
| 2026-11-28T15:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 9.36 | -0.06 | exit signal |
| 2026-11-28T13:00 | Connors RSI(2) · 1h | sell | XRP-USD | 19.40 | -0.24 | exit signal |
| 2026-11-28T12:00 | Stochastic reversion · 1h | buy | XRP-USD | 17.22 | — | entry signal |
| 2026-11-28T12:00 | Bollinger reversion · 1h | buy | XRP-USD | 2.90 | — | entry signal |
| 2026-11-28T12:00 | Bollinger reversion · 1h | buy | SOL-USD | 10.39 | — | entry signal |
| 2026-11-28T12:00 | EMA 20/50 cross · 1h | sell | SOL-USD | 8.06 | -0.18 | exit signal |
| 2026-11-28T11:00 | Stochastic reversion · 1h | buy | DOGE-USD | 17.23 | — | entry signal |
| 2026-11-28T10:50 | Donchian 55/20 · 1h | sell | DOGE-USD | 12.07 | -0.13 | stop-loss |
| 2026-11-28T10:45 | Donchian 55/20 · 1h | buy | DOGE-USD | 12.20 | — | entry |
| 2026-11-28T10:40 | Donchian 55/20 · 1h | sell | DOGE-USD | 14.36 | -0.30 | stop-loss |
| 2026-11-28T10:00 | VWAP reversion · 1h | buy | XRP-USD | 21.17 | — | entry signal |
| 2026-11-28T09:00 | OBV trend · 1h | sell | SOL-USD | 10.84 | -0.25 | exit signal |
| 2026-11-28T09:00 | EMA 20/50 cross · 1h | sell | XRP-USD | 10.83 | -0.14 | exit signal |
| 2026-11-28T06:00 | Connors RSI(2) · 1h | buy | XRP-USD | 19.63 | — | entry signal |
| 2026-11-28T06:00 | Connors RSI(2) · 1h | buy | SOL-USD | 19.63 | — | entry signal |
| 2026-11-28T06:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.63 | — | entry signal |
| 2026-11-28T06:00 | Trend pullback · 1h | sell | DOGE-USD | 22.16 | -0.53 | exit signal |
| 2026-11-28T05:00 | OBV trend · 1h | sell | DOGE-USD | 4.72 | -0.05 | target is flat |
| 2026-11-28T05:00 | Triple EMA stack · 1h | sell | DOGE-USD | 16.05 | -0.01 | exit signal |
| 2026-11-28T05:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 6.58 | 0.14 | exit signal |
| 2026-11-28T04:40 | OBV trend · 1h | buy | DOGE-USD | 4.78 | — | entry |
| 2026-11-28T04:30 | OBV trend · 1h | sell | DOGE-USD | 4.78 | -0.03 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-09-30 19:05:05.000180+00:00 -> 2026-11-28 19:15:05.000180+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
