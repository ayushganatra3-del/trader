# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T02:45:05.000134+00:00 · 81065 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.66 (-24.34%)

Closed trades 269, win rate 36.1%, fees £7.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 2130 decisions in 426 calls, $0.0298 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T02:45 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-02T02:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T02:45 | 4 / 1 / 0 | ETH-USD 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| Stochastic reversion | TNA | 2.74 | +9.57% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.85 | 15.85 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.66 | 4.66 | 0 | — | 6.07 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.14 | 2.15 | 70 | 45.7 | 9.31 | 1.48 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.58 | 1.22 | -5.59 | 224 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.96 | -1.04 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 97.81 | -2.19 | 0 | — | -3.05 | -0.68 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.80 | -2.20 | 265 | 34.0 | 4.58 | 1.51 | -4.98 | 181 |
| 12 | Three white soldiers · 1h | momentum | 97.11 | -2.89 | 26 | 19.2 | -2.04 | -1.40 | -6.65 | 26 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.17 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -2.12 | -2.33 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.24 | -6.76 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.55 | -8.45 | 28 | 39.3 | -43.34 | -1.69 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.69 | -10.31 | 123 | 23.6 | -5.29 | -3.97 | -6.82 | 18 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.72 | -16.28 | 21 | 19.0 | -15.36 | -3.45 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.73 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.05 | -3.12 | -20.11 | 147 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.27 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.79 | -5.83 | -16.34 | 65 |
| 27 | Parabolic SAR · 1h | trend | 79.10 | -20.90 | 231 | 28.6 | -24.83 | -5.73 | -28.40 | 180 |
| 28 | Volume breakout · 1h | breakout | 79.10 | -20.90 | 200 | 34.0 | -17.75 | -7.38 | -20.24 | 63 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.88 | -5.42 | -26.59 | 197 |
| 31 | Max aggression: 1-day momentum | meta | 75.50 | -24.50 | 36 | 30.6 | -50.59 | -2.91 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.45 | -24.55 | 149 | 23.5 | -23.57 | -5.82 | -26.53 | 152 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.97 | -25.03 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.88 | -25.12 | 277 | 19.9 | -33.77 | -5.91 | -38.27 | 286 |
| 35 | Connors RSI(2) · 1h | reversion | 74.79 | -25.21 | 258 | 39.5 | -15.89 | -7.02 | -16.49 | 65 |
| 36 | Donchian 55/20 · 1h | breakout | 74.45 | -25.55 | 99 | 12.1 | -26.74 | -6.92 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.49 | -26.51 | 125 | 15.2 | -25.08 | -6.11 | -26.73 | 96 |
| 38 | Daily: Momentum burst | daily | 72.89 | -27.11 | 31 | 16.1 | -30.56 | -4.08 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.98 | -29.02 | 227 | 18.5 | -34.60 | -6.12 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.86 | -30.14 | 3 | 0.0 | -28.50 | -5.00 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.17 | -30.83 | 225 | 23.1 | -29.90 | -7.78 | -32.16 | 206 |
| 42 | MACD zero-line · 1h | trend | 67.77 | -32.23 | 206 | 16.5 | -28.89 | -7.07 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.92 | -33.08 | 345 | 19.1 | -36.09 | -8.86 | -38.08 | 210 |
| 44 | Stochastic reversion · 1h | reversion | 66.47 | -33.53 | 437 | 40.3 | -33.99 | -3.54 | -42.28 | 416 |
| 45 | RSI momentum · 1h | momentum | 66.01 | -33.99 | 212 | 15.6 | -36.78 | -7.52 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.05 | -34.95 | 192 | 16.7 | -35.44 | -7.39 | -40.44 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.61 | -35.39 | 139 | 9.4 | -33.23 | -9.19 | -34.83 | 121 |
| 48 | Triple EMA stack · 1h | trend | 64.26 | -35.74 | 186 | 14.5 | -35.88 | -8.78 | -37.62 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.09 | -35.91 | 486 | 26.3 | -34.23 | -6.24 | -38.13 | 333 |
| 50 | Heikin-Ashi · 1h | trend | 63.32 | -36.68 | 599 | 23.5 | -40.76 | -7.38 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.19 | -36.81 | 575 | 32.7 | -34.42 | -4.91 | -39.25 | 188 |
| 52 | EMA 9/21 cross · 1h | trend | 61.61 | -38.39 | 326 | 12.6 | -39.19 | -7.92 | -44.28 | 300 |
| 53 | MACD cross · 1h | trend | 60.96 | -39.04 | 514 | 21.0 | -48.43 | -8.46 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -25.79 | -3.44 | -29.75 | 275 |
| 55 | CCI reversion · 1h | reversion | 55.35 | -44.65 | 492 | 39.8 | -46.13 | -7.04 | -52.67 | 488 |
| 56 | VWAP momentum · 1h | momentum | 53.55 | -46.45 | 1172 | 22.8 | -55.06 | -10.85 | -57.18 | 1161 |
| 57 | Bollinger reversion · 1h | reversion | 52.88 | -47.12 | 422 | 36.7 | -38.86 | -4.61 | -44.87 | 432 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.90 | -8.94 | -57.14 | 679 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.44 | -8.62 | -58.95 | 575 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -39.73 | -98.88 | 5270 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.57 | -29.26 | -81.94 | 1350 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.16 | -39.13 | -93.16 | 2343 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -28.33 | -89.32 | 1826 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.10 | -29.93 | -89.37 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.90 | -24.37 | -87.05 | 1886 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -43.28 | -97.90 | 3310 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.20 | -42.03 | -96.20 | 3315 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -32.20 | -92.51 | 2103 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.68 | -29.06 | -80.42 | 1524 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -56.06 | -99.69 | 6124 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.71 | -31.56 | -91.77 | 2433 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.95 | -33.83 | -93.97 | 3093 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.08 | -99.79 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -39.40 | -92.52 | 2163 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.14 | -17.83 | -48.92 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.13 | -21.13 | -76.29 | 1604 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.08 | -45.43 | -97.08 | 3184 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -55.23 | -99.06 | 5005 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.28 | -21.09 | -68.02 | 1191 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.78 | -37.89 | -93.79 | 2616 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.33 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.89 | -27.69 | -82.16 | 1622 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -64.23 | -99.72 | 6332 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.60 | -30.96 | -91.60 | 2441 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.39 | -20.25 | -83.44 | 1953 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.77 | -32.48 | -91.81 | 2115 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.04 | -45.36 | -98.04 | 3945 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.30 | -41.87 | -89.30 | 2150 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.77 | -27.24 | -66.77 | 770 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.39 | -22.54 | -69.87 | 1145 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.49 | -19.19 | -84.51 | 1804 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -47.58 | -97.96 | 4299 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -84.82 | -99.93 | 8147 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.58 | -5.96 | -52.48 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.63 | -0.04 | exit signal |
| 2026-12-02T02:00 | Triple EMA stack · 1h | sell | XRP-USD | 4.48 | -0.04 | exit signal |
| 2026-12-02T02:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.77 | -0.03 | exit signal |
| 2026-12-02T01:01 | Bollinger reversion · 1h | buy | SOL-USD | 2.65 | — | rebalance up |
| 2026-12-02T01:01 | Bollinger reversion · 1h | sell | XRP-USD | 2.65 | -0.01 | rebalance down |
| 2026-12-02T01:00 | Stochastic reversion · 1h | buy | BTC-USD | 5.55 | — | entry signal |
| 2026-12-02T01:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.50 | -0.03 | rebalance down |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | SOL-USD | 5.30 | — | entry signal |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | ETH-USD | 10.58 | — | entry signal |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | BTC-USD | 10.58 | — | entry signal |
| 2026-12-02T01:00 | Triple EMA stack · 1h | sell | SOL-USD | 5.73 | -0.07 | exit signal |
| 2026-12-02T01:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 1.10 | -0.00 | exit signal |
| 2026-12-02T00:25 | Connors RSI(2) · 1h | buy | SOL-USD | 3.73 | — | rebalance up |
| 2026-12-02T00:00 | Bollinger reversion · 1h | buy | XRP-USD | 13.23 | — | entry signal |
| 2026-12-02T00:00 | Trend pullback · 1h | sell | XRP-USD | 22.36 | -0.33 | exit signal |
| 2026-12-02T00:00 | Ichimoku · 1h | sell | XRP-USD | 10.44 | -0.08 | exit signal |
| 2026-12-02T00:00 | Ichimoku · 1h | sell | SOL-USD | 10.38 | 0.03 | exit signal |
| 2026-12-02T00:00 | Triple EMA stack · 1h | sell | BTC-USD | 5.68 | -0.12 | exit signal |
| 2026-12-02T00:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.80 | — | entry |
| 2026-12-02T00:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.95 | -0.06 | exit signal |
| 2026-12-01T23:25 | Connors RSI(2) · 1h | buy | XRP-USD | 10.92 | — | rebalance up |
| 2026-12-01T23:25 | Connors RSI(2) · 1h | sell | BTC-USD | 18.45 | -0.37 | stop-loss |
| 2026-12-01T23:01 | Stochastic reversion · 1h | buy | ETH-USD | 16.62 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | XRP-USD | 7.77 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | SOL-USD | 14.97 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | DOGE-USD | 14.97 | — | entry signal |
| 2026-12-01T23:01 | Donchian 20/10 · 1h | sell | SOL-USD | 3.51 | -0.05 | exit signal |
| 2026-12-01T23:01 | Donchian 20/10 · 1h | sell | BTC-USD | 3.50 | -0.06 | exit signal |
| 2026-12-01T23:01 | OBV trend · 1h | sell | SOL-USD | 3.89 | -0.02 | exit signal |
| 2026-12-01T23:01 | RSI momentum · 1h | buy | XRP-USD | 3.67 | — | entry |
| 2026-12-01T23:01 | RSI momentum · 1h | sell | DOGE-USD | 5.41 | 0.07 | exit signal |
| 2026-12-01T23:01 | RSI momentum · 1h | sell | BTC-USD | 1.61 | -0.03 | exit signal |
| 2026-12-01T23:01 | ROC + volume · 1h | sell | XRP-USD | 3.00 | -0.04 | exit signal |
| 2026-12-01T23:01 | VWAP momentum · 1h | sell | XRP-USD | 1.04 | -0.02 | exit signal |
| 2026-12-01T23:01 | Trend pullback · 1h | sell | DOGE-USD | 22.40 | -0.32 | exit signal |
| 2026-12-01T23:01 | Ichimoku · 1h | sell | BTC-USD | 10.36 | -0.15 | exit signal |
| 2026-12-01T23:01 | Supertrend · 1h | buy | XRP-USD | 2.63 | — | entry |
| 2026-12-01T23:01 | Supertrend · 1h | buy | SOL-USD | 3.23 | — | entry |
| 2026-12-01T23:01 | Supertrend · 1h | sell | ETH-USD | 2.87 | -0.07 | exit signal |
| 2026-12-01T23:01 | Supertrend · 1h | sell | BTC-USD | 2.98 | -0.08 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 02:45:05.000134+00:00 -> 2026-12-02 02:55:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
