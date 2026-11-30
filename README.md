# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T13:51:05.000125+00:00 · 79162 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.23 | -0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 10650 decisions in 2133 calls, $0.1488 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T13:51 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-11-30T13:51 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T13:51 | 0 / 4 / 1 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.59 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.98 | 16.98 | 0 | — | 15.04 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.11 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.53 | 6.53 | 0 | — | 4.92 | 1.61 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.53 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.67 | -1.33 | 225 | 31.6 | 0.05 | 0.10 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 96.11 | -3.89 | 24 | 12.5 | -2.34 | -1.75 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 96.10 | -3.90 | 0 | — | -4.97 | -1.16 | -11.71 | 1 |
| 11 | Copy: Hedge-fund gurus (GURU) | copy | 95.50 | -4.50 | 0 | — | -4.63 | -0.84 | -13.24 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.41 | -4.59 | 172 | 32.6 | -2.70 | -2.90 | -4.04 | 51 |
| 13 | Agent (rotation) | meta | 95.32 | -4.68 | 236 | 28.8 | 2.69 | 0.92 | -4.98 | 155 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.59 | -7.38 | 2 |
| 15 | Copy: Insider buying | copy | 95.02 | -4.98 | 64 | 42.2 | 2.84 | 0.69 | -14.79 | 61 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.87 | -9.13 | 0 | — | -10.32 | -2.13 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.45 | -9.55 | 118 | 23.7 | -4.59 | -3.28 | -6.94 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.37 | -11.63 | 490 | 33.9 | -7.99 | -2.05 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.67 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.20 | -15.80 | 20 | 20.0 | -14.90 | -3.24 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -15.40 | -5.56 | -17.38 | 78 |
| 25 | Opening range 15m | breakout | 80.10 | -19.90 | 618 | 31.9 | -17.45 | -4.55 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.85 | -23.15 | 221 | 27.1 | -29.41 | -7.25 | -30.90 | 183 |
| 27 | Max aggression: 5-day momentum | meta | 76.73 | -23.27 | 27 | 37.0 | -51.07 | -2.47 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.24 | -23.75 | 183 | 30.1 | -21.70 | -9.13 | -21.71 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.96 | -24.04 | 253 | 39.1 | -14.42 | -6.52 | -14.82 | 61 |
| 30 | Agent (aggressive) | meta | 75.68 | -24.32 | 115 | 33.0 | -13.06 | -3.66 | -14.14 | 82 |
| 31 | Agent | meta | 75.31 | -24.69 | 253 | 35.6 | -26.22 | -5.86 | -26.92 | 191 |
| 32 | Keltner breakout · 1h | breakout | 73.29 | -26.71 | 147 | 23.8 | -25.97 | -6.38 | -26.80 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 73.24 | -26.76 | 93 | 12.9 | -28.95 | -7.65 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.21 | -27.79 | 121 | 14.9 | -27.62 | -6.96 | -28.95 | 96 |
| 35 | Daily: Momentum burst | daily | 71.75 | -28.25 | 31 | 16.1 | -31.52 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.54 | -28.46 | 274 | 19.7 | -36.44 | -6.75 | -38.40 | 283 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.44 | -29.56 | 3 | 0.0 | -22.00 | -2.59 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 68.77 | -31.23 | 3 | 0.0 | -29.53 | -5.22 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.58 | -31.42 | 225 | 18.7 | -34.99 | -6.60 | -38.31 | 212 |
| 40 | Stochastic reversion · 1h | reversion | 68.41 | -31.59 | 428 | 40.2 | -29.74 | -2.95 | -42.39 | 422 |
| 41 | Bollinger breakout · 1h | breakout | 67.94 | -32.06 | 220 | 23.2 | -29.54 | -7.67 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 66.20 | -33.80 | 35 | 28.6 | -55.22 | -3.49 | -63.62 | 36 |
| 43 | OBV trend · 1h | momentum | 65.38 | -34.62 | 341 | 19.1 | -37.16 | -9.19 | -38.01 | 210 |
| 44 | MACD zero-line · 1h | trend | 65.06 | -34.94 | 206 | 16.5 | -32.93 | -8.58 | -34.87 | 186 |
| 45 | RSI momentum · 1h | momentum | 63.88 | -36.12 | 208 | 15.4 | -39.07 | -8.32 | -40.56 | 188 |
| 46 | EMA 20/50 cross · 1h | trend | 63.83 | -36.17 | 136 | 8.8 | -36.25 | -10.12 | -37.08 | 115 |
| 47 | Triple EMA stack · 1h | trend | 63.67 | -36.33 | 180 | 15.0 | -39.12 | -9.63 | -39.74 | 157 |
| 48 | MFI reversion · 1h | reversion | 63.51 | -36.49 | 532 | 33.8 | -32.39 | -4.72 | -38.90 | 194 |
| 49 | Donchian 20/10 · 1h | breakout | 63.23 | -36.77 | 188 | 17.0 | -36.71 | -7.86 | -39.62 | 199 |
| 50 | ROC + volume · 1h | momentum | 61.61 | -38.39 | 477 | 26.8 | -36.57 | -6.86 | -38.32 | 343 |
| 51 | Heikin-Ashi · 1h | trend | 61.55 | -38.45 | 579 | 21.8 | -44.80 | -8.47 | -47.60 | 636 |
| 52 | EMA 9/21 cross · 1h | trend | 59.42 | -40.58 | 322 | 12.7 | -42.86 | -9.47 | -45.29 | 310 |
| 53 | MACD cross · 1h | trend | 58.97 | -41.03 | 502 | 20.9 | -49.66 | -9.21 | -53.18 | 503 |
| 54 | Agent (ML meta-label) | meta | 55.48 | -44.52 | 2076 | 25.4 | -21.52 | -2.77 | -25.56 | 309 |
| 55 | CCI reversion · 1h | reversion | 53.61 | -46.39 | 477 | 38.4 | -49.75 | -7.78 | -55.11 | 496 |
| 56 | VWAP momentum · 1h | momentum | 52.01 | -47.99 | 1128 | 21.4 | -57.08 | -11.47 | -58.60 | 1175 |
| 57 | Bollinger reversion · 1h | reversion | 51.81 | -48.19 | 417 | 36.5 | -39.89 | -4.79 | -45.50 | 432 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.54 | -9.36 | -59.17 | 695 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.77 | -8.82 | -59.48 | 587 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -40.02 | -98.96 | 5333 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.15 | -31.49 | -83.16 | 1403 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.73 | -42.24 | -93.73 | 2384 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.56 | -28.85 | -89.61 | 1859 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.18 | -33.33 | -90.30 | 2206 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.46 | -24.54 | -87.50 | 1915 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.04 | -45.90 | -98.07 | 3372 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.57 | -45.51 | -96.57 | 3359 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.89 | -33.19 | -92.89 | 2083 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.70 | -34.24 | -81.70 | 1535 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -55.11 | -99.68 | 6223 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.18 | -34.21 | -92.29 | 2462 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.24 | -34.32 | -94.24 | 3121 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.70 | -99.79 | 6015 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.89 | -41.49 | -92.93 | 2236 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.04 | -18.40 | -50.03 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.46 | -22.63 | -77.82 | 1620 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.25 | -48.08 | -97.25 | 3180 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.41 | -99.03 | 5050 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.04 | -22.72 | -69.23 | 1209 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.13 | -41.79 | -94.20 | 2651 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.80 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.19 | -30.76 | -83.42 | 1648 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -64.49 | -99.72 | 6433 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.49 | -30.68 | -91.52 | 2458 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.33 | -20.16 | -83.61 | 1971 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.37 | -32.89 | -91.52 | 2151 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -47.29 | -98.13 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.31 | -42.27 | -89.43 | 2183 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.03 | -27.37 | -67.04 | 780 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.20 | -25.07 | -71.28 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -19.22 | -84.64 | 1838 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.90 | -47.51 | -97.92 | 4353 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -97.87 | -99.93 | 8206 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.42 | -5.73 | -52.60 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T12:00 | OBV trend · 1h | sell | ETH-USD | 4.12 | -0.05 | exit signal |
| 2026-11-30T12:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 10.52 | -0.18 | exit signal |
| 2026-11-30T11:00 | CCI reversion · 1h | buy | BTC-USD | 4.87 | — | entry signal |
| 2026-11-30T11:00 | Bollinger reversion · 1h | buy | BTC-USD | 12.98 | — | entry signal |
| 2026-11-30T11:00 | Connors RSI(2) · 1h | sell | SOL-USD | 19.01 | 0.03 | exit signal |
| 2026-11-30T11:00 | OBV trend · 1h | buy | ETH-USD | 4.17 | — | entry signal |
| 2026-11-30T10:00 | Connors RSI(2) · 1h | buy | SOL-USD | 18.97 | — | entry signal |
| 2026-11-30T10:00 | OBV trend · 1h | sell | SOL-USD | 4.17 | -0.03 | exit signal |
| 2026-11-30T10:00 | Triple EMA stack · 1h | buy | ETH-USD | 3.33 | — | rebalance up |
| 2026-11-30T10:00 | Triple EMA stack · 1h | sell | BTC-USD | 12.59 | -0.21 | exit signal |
| 2026-11-30T10:00 | EMA 20/50 cross · 1h | sell | XRP-USD | 7.56 | -0.12 | exit signal |
| 2026-11-30T08:01 | EMA 20/50 cross · 1h | buy | XRP-USD | 7.69 | — | entry signal |
| 2026-11-30T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.22 | -0.01 | exit signal |
| 2026-11-30T07:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.21 | -0.03 | exit signal |
| 2026-11-30T06:02 | Triple EMA stack · 1h | sell | BTC-USD | 3.20 | -0.01 | rebalance down |
| 2026-11-30T06:00 | Triple EMA stack · 1h | buy | ETH-USD | 12.80 | — | entry signal |
| 2026-11-30T05:00 | Heikin-Ashi · 1h | buy | SOL-USD | 3.24 | — | entry signal |
| 2026-11-30T05:00 | Heikin-Ashi · 1h | buy | ETH-USD | 3.24 | — | entry signal |
| 2026-11-30T05:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 9.18 | — | entry signal |
| 2026-11-30T02:00 | Triple EMA stack · 1h | buy | BTC-USD | 16.01 | — | entry signal |
| 2026-11-30T01:00 | MFI reversion · 1h | sell | ETH-USD | 5.41 | 0.04 | exit signal |
| 2026-11-30T01:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 10.70 | — | entry signal |
| 2026-11-30T00:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.02 | 0.07 | exit signal |
| 2026-11-30T00:00 | OBV trend · 1h | buy | SOL-USD | 4.19 | — | entry signal |
| 2026-11-30T00:00 | OBV trend · 1h | buy | DOGE-USD | 10.86 | — | entry signal |
| 2026-11-30T00:00 | Trend pullback · 1h | buy | DOGE-USD | 22.56 | — | entry signal |
| 2026-11-29T23:15 | EMA 9/21 cross · 1h | sell | ETH-USD | 4.51 | -0.06 | stop-loss |
| 2026-11-29T23:10 | EMA 9/21 cross · 1h | sell | BTC-USD | 3.65 | -0.08 | stop-loss |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | buy | ETH-USD | 4.57 | — | entry |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | sell | SOL-USD | 4.47 | -0.12 | stop-loss |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | sell | DOGE-USD | 4.48 | -0.11 | stop-loss |
| 2026-11-29T22:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.95 | — | entry signal |
| 2026-11-29T22:00 | Volume breakout · 1h | sell | SOL-USD | 18.85 | -0.35 | exit signal |
| 2026-11-29T22:00 | Volume breakout · 1h | sell | DOGE-USD | 18.93 | -0.27 | exit signal |
| 2026-11-29T22:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.89 | -0.04 | exit signal |
| 2026-11-29T21:45 | OBV trend · 1h | sell | BTC-USD | 10.79 | -0.15 | stop-loss |
| 2026-11-29T21:45 | EMA 20/50 cross · 1h | sell | BTC-USD | 7.92 | -0.17 | stop-loss |
| 2026-11-29T21:40 | OBV trend · 1h | sell | SOL-USD | 4.27 | -0.08 | stop-loss |
| 2026-11-29T21:40 | Triple EMA stack · 1h | sell | SOL-USD | 15.93 | -0.35 | stop-loss |
| 2026-11-29T21:40 | EMA 20/50 cross · 1h | sell | SOL-USD | 9.03 | -0.23 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 13:51:05.000125+00:00 -> 2026-11-30 14:01:05.000125+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
