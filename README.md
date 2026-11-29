# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T14:36:05.000105+00:00 · 78111 ticks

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

Today: 11337 decisions in 2268 calls, $0.1585 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T14:36 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-11-29T14:36 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T14:36 | 4 / 1 / 0 | SOL-USD 62% |  |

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
| 8 | Gap and go | momentum | 98.45 | -1.54 | 225 | 31.6 | 0.12 | 0.13 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.34 | -1.77 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.17 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.61 | -7.38 | 2 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 2.58 | 0.89 | -4.98 | 157 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -1.59 | -0.17 | -14.79 | 66 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.15 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -4.76 | -3.46 | -6.94 | 18 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.99 | -2.06 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.90 | -18.10 | 84 | 19.0 | -17.19 | -6.08 | -17.51 | 80 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.45 | -4.59 | -24.19 | 679 |
| 26 | Volume breakout · 1h | breakout | 76.90 | -23.10 | 181 | 30.4 | -21.56 | -8.62 | -21.87 | 71 |
| 27 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -28.97 | -7.17 | -30.90 | 181 |
| 28 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 29 | Connors RSI(2) · 1h | reversion | 75.79 | -24.21 | 251 | 38.6 | -15.00 | -6.87 | -15.20 | 61 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -25.55 | -6.30 | -26.89 | 149 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -28.91 | -7.70 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -27.00 | -6.85 | -28.42 | 94 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.52 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -35.92 | -6.67 | -38.24 | 278 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 69.19 | -30.81 | 3 | 0.0 | -28.44 | -5.01 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -35.46 | -6.75 | -39.13 | 214 |
| 40 | Stochastic reversion · 1h | reversion | 68.33 | -31.68 | 427 | 40.3 | -29.61 | -2.96 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -30.19 | -7.93 | -31.73 | 213 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.98 | -3.72 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -37.63 | -9.37 | -37.64 | 211 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -34.64 | -9.80 | -35.35 | 107 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -32.73 | -8.58 | -35.87 | 183 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -38.73 | -9.61 | -39.46 | 160 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -38.65 | -8.27 | -40.56 | 185 |
| 48 | MFI reversion · 1h | reversion | 63.33 | -36.67 | 531 | 33.7 | -34.41 | -5.21 | -38.87 | 192 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.37 | -8.12 | -40.56 | 199 |
| 50 | Heikin-Ashi · 1h | trend | 61.52 | -38.48 | 573 | 21.8 | -45.25 | -8.68 | -47.97 | 637 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.92 | -7.22 | -39.77 | 341 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -42.09 | -9.36 | -45.52 | 306 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.76 | -9.59 | -54.43 | 507 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -21.41 | -2.68 | -26.81 | 301 |
| 55 | CCI reversion · 1h | reversion | 53.53 | -46.47 | 475 | 38.3 | -49.66 | -7.83 | -55.11 | 495 |
| 56 | Bollinger reversion · 1h | reversion | 51.89 | -48.11 | 417 | 36.5 | -39.75 | -4.81 | -45.50 | 431 |
| 57 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -57.62 | -11.74 | -59.77 | 1179 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.24 | -9.30 | -59.35 | 684 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.86 | -8.94 | -59.48 | 589 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -41.68 | -99.01 | 5345 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.83 | -31.30 | -83.15 | 1403 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.69 | -42.15 | -93.74 | 2382 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.48 | -28.74 | -89.65 | 1855 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.48 | -33.66 | -90.72 | 2210 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.78 | -25.62 | -87.92 | 1909 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.99 | -45.66 | -98.05 | 3365 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.63 | -46.81 | -96.66 | 3357 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.78 | -33.33 | -92.79 | 2068 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.54 | -34.30 | -81.58 | 1529 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -56.97 | -99.68 | 6223 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.35 | -35.16 | -92.48 | 2469 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -34.91 | -94.06 | 3102 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.80 | -64.84 | -99.80 | 6025 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.80 | -41.59 | -92.87 | 2229 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.91 | -18.46 | -50.33 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.38 | -22.59 | -77.76 | 1614 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.39 | -51.24 | -97.39 | 3190 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -58.10 | -99.03 | 5039 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.01 | -23.19 | -69.33 | 1212 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.27 | -43.71 | -94.35 | 2655 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.85 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.25 | -30.89 | -83.68 | 1651 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.06 | -99.72 | 6442 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.36 | -31.14 | -91.42 | 2461 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.16 | -20.61 | -83.44 | 1969 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.19 | -33.06 | -91.33 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -48.71 | -98.11 | 3990 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.42 | -42.58 | -89.66 | 2180 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.17 | -28.14 | -67.27 | 780 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.05 | -25.22 | -71.47 | 1154 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.22 | -19.45 | -84.65 | 1833 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.93 | -48.87 | -97.95 | 4350 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -103.39 | -99.94 | 8234 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.20 | -5.92 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-29T14:05 | Stochastic reversion · 1h | buy | BTC-USD | 17.08 | — | entry |
| 2026-11-29T14:00 | CCI reversion · 1h | buy | BTC-USD | 4.11 | — | entry |
| 2026-11-29T14:00 | CCI reversion · 1h | sell | SOL-USD | 4.11 | 0.04 | exit signal |
| 2026-11-29T14:00 | Stochastic reversion · 1h | sell | XRP-USD | 17.38 | 0.28 | exit signal |
| 2026-11-29T14:00 | Stochastic reversion · 1h | sell | BTC-USD | 16.59 | -0.14 | target is flat |
| 2026-11-29T14:00 | Bollinger reversion · 1h | sell | XRP-USD | 10.44 | 0.11 | exit signal |
| 2026-11-29T14:00 | Bollinger reversion · 1h | sell | ETH-USD | 12.95 | -0.00 | exit signal |
| 2026-11-29T14:00 | Bollinger reversion · 1h | sell | BTC-USD | 12.95 | -0.00 | exit signal |
| 2026-11-29T14:00 | Volume breakout · 1h | buy | SOL-USD | 19.20 | — | entry signal |
| 2026-11-29T14:00 | Volume breakout · 1h | buy | DOGE-USD | 19.20 | — | entry signal |
| 2026-11-29T14:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.45 | — | entry signal |
| 2026-11-29T14:00 | Squeeze breakout · 1h | buy | DOGE-USD | 20.45 | — | entry signal |
| 2026-11-29T14:00 | Heikin-Ashi · 1h | buy | SOL-USD | 3.24 | — | entry signal |
| 2026-11-29T14:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 3.24 | — | entry signal |
| 2026-11-29T13:25 | Stochastic reversion · 1h | buy | BTC-USD | 16.73 | — | entry |
| 2026-11-29T13:25 | Bollinger reversion · 1h | buy | ETH-USD | 4.34 | — | rebalance up |
| 2026-11-29T13:25 | Bollinger reversion · 1h | buy | BTC-USD | 4.34 | — | rebalance up |
| 2026-11-29T13:25 | Bollinger reversion · 1h | sell | DOGE-USD | 8.77 | 0.16 | take-profit |
| 2026-11-29T13:20 | Stochastic reversion · 1h | sell | BTC-USD | 16.73 | -0.09 | target is flat |
| 2026-11-29T13:10 | Stochastic reversion · 1h | buy | BTC-USD | 16.82 | — | entry |
| 2026-11-29T13:00 | Stochastic reversion · 1h | sell | BTC-USD | 16.82 | -0.12 | target is flat |
| 2026-11-29T13:00 | Bollinger reversion · 1h | buy | XRP-USD | 6.06 | — | rebalance up |
| 2026-11-29T13:00 | Bollinger reversion · 1h | sell | SOL-USD | 8.57 | -0.04 | exit signal |
| 2026-11-29T12:15 | Stochastic reversion · 1h | buy | BTC-USD | 16.94 | — | entry |
| 2026-11-29T12:10 | Stochastic reversion · 1h | sell | BTC-USD | 16.94 | 0.02 | target is flat |
| 2026-11-29T12:00 | MFI reversion · 1h | buy | ETH-USD | 5.37 | — | entry signal |
| 2026-11-29T12:00 | CCI reversion · 1h | buy | SOL-USD | 4.06 | — | entry signal |
| 2026-11-29T12:00 | CCI reversion · 1h | buy | ETH-USD | 4.45 | — | entry signal |
| 2026-11-29T12:00 | Bollinger reversion · 1h | buy | XRP-USD | 4.26 | — | entry signal |
| 2026-11-29T12:00 | Bollinger reversion · 1h | buy | SOL-USD | 8.61 | — | entry signal |
| 2026-11-29T12:00 | Bollinger reversion · 1h | buy | ETH-USD | 8.61 | — | entry signal |
| 2026-11-29T12:00 | Bollinger reversion · 1h | buy | DOGE-USD | 8.61 | — | entry signal |
| 2026-11-29T12:00 | Bollinger reversion · 1h | buy | BTC-USD | 8.61 | — | entry signal |
| 2026-11-29T12:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.96 | 0.02 | exit signal |
| 2026-11-29T11:25 | Stochastic reversion · 1h | buy | BTC-USD | 16.92 | — | entry |
| 2026-11-29T11:25 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.94 | — | entry |
| 2026-11-29T11:20 | Stochastic reversion · 1h | sell | BTC-USD | 16.92 | -0.03 | target is flat |
| 2026-11-29T11:20 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.90 | -0.06 | target is flat |
| 2026-11-29T11:15 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.96 | — | entry |
| 2026-11-29T11:05 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.97 | 0.02 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 14:36:05.000105+00:00 -> 2026-11-29 14:46:05.000105+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
