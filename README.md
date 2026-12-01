# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T19:15:05.000134+00:00 · 80661 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 266, win rate 35.7%, fees £7.19, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.21 | -0.02 |
| LABU | 30.22 | +0.07 |
| TNA | 15.17 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 31953 decisions in 2922 calls, $0.3981 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T19:15 | 3 / 15 / 12 | cash |  |
| Breezy | 2026-12-01T19:15 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-01T19:15 | 7 / 20 / 3 | MSTR 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.32 | 16.32 | 0 | — | 15.65 | 5.23 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.44 | 4.44 | 0 | — | 4.26 | 1.47 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.35 | 2.35 | 70 | 45.7 | 9.55 | 1.52 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.50 | -0.50 | 245 | 31.0 | 2.27 | 0.80 | -6.49 | 228 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.11 | -0.89 | 0 | — | -0.53 | 0.03 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.80 | -2.20 | 250 | 30.8 | 4.41 | 1.47 | -4.98 | 182 |
| 11 | Hold SPY | benchmark | 97.76 | -2.24 | 0 | — | -3.15 | -0.72 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.08 | -2.92 | 26 | 19.2 | -1.82 | -1.26 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.05 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.70 | -5.30 | 180 | 32.8 | -2.11 | -2.24 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.03 | -6.97 | 0 | — | -8.74 | -1.79 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.24 | -8.76 | 28 | 39.3 | -43.51 | -1.72 | -67.33 | 22 |
| 18 | Trend pullback · 1h | trend | 90.90 | -9.10 | 120 | 24.2 | -3.17 | -2.66 | -6.01 | 20 |
| 19 | Opening range 30m | breakout | 90.35 | -9.65 | 515 | 35.1 | -2.54 | -0.67 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.94 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.54 | -16.46 | 21 | 19.0 | -15.36 | -3.34 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.42 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Opening range 15m | breakout | 81.66 | -18.34 | 652 | 32.7 | -13.31 | -3.54 | -21.36 | 680 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.56 | -6.24 | -17.76 | 67 |
| 27 | Volume breakout · 1h | breakout | 79.17 | -20.83 | 197 | 33.5 | -17.83 | -7.46 | -20.24 | 68 |
| 28 | Parabolic SAR · 1h | trend | 78.98 | -21.02 | 230 | 28.7 | -24.82 | -5.78 | -28.39 | 179 |
| 29 | Agent (aggressive) | meta | 77.56 | -22.44 | 122 | 34.4 | -11.14 | -2.97 | -13.76 | 87 |
| 30 | Max aggression: 1-day momentum | meta | 75.88 | -24.12 | 36 | 30.6 | -50.32 | -2.90 | -63.62 | 36 |
| 31 | Agent | meta | 75.69 | -24.31 | 266 | 35.7 | -25.17 | -5.58 | -26.51 | 195 |
| 32 | Keltner breakout · 1h | breakout | 75.60 | -24.40 | 148 | 23.6 | -24.08 | -6.03 | -27.17 | 154 |
| 33 | Connors RSI(2) · 1h | reversion | 75.45 | -24.55 | 256 | 39.5 | -15.26 | -6.89 | -15.63 | 63 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 75.42 | -24.58 | 3 | 0.0 | -16.95 | -1.81 | -33.66 | 1 |
| 35 | ADX DI cross · 1h | trend | 74.85 | -25.15 | 277 | 19.9 | -34.44 | -6.08 | -39.54 | 286 |
| 36 | Donchian 55/20 · 1h | breakout | 74.74 | -25.26 | 98 | 12.2 | -26.34 | -6.80 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 74.28 | -25.72 | 121 | 14.9 | -25.05 | -6.07 | -27.08 | 98 |
| 38 | Daily: Momentum burst | daily | 72.92 | -27.08 | 31 | 16.1 | -30.52 | -4.11 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.05 | -28.95 | 225 | 18.7 | -35.27 | -6.26 | -40.94 | 220 |
| 40 | Hold BTC | benchmark | 70.78 | -29.21 | 3 | 0.0 | -27.50 | -4.71 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.26 | -30.74 | 225 | 23.1 | -30.53 | -8.05 | -33.00 | 207 |
| 42 | MACD zero-line · 1h | trend | 67.63 | -32.37 | 206 | 16.5 | -29.31 | -7.28 | -33.29 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 67.05 | -32.95 | 436 | 40.4 | -33.11 | -3.46 | -42.33 | 416 |
| 44 | OBV trend · 1h | momentum | 66.97 | -33.03 | 344 | 19.2 | -35.15 | -8.65 | -37.19 | 207 |
| 45 | RSI momentum · 1h | momentum | 66.03 | -33.97 | 209 | 15.3 | -35.91 | -7.33 | -38.94 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.23 | -34.77 | 190 | 16.8 | -34.79 | -7.25 | -40.13 | 202 |
| 47 | EMA 20/50 cross · 1h | trend | 64.76 | -35.24 | 138 | 9.4 | -33.30 | -9.22 | -35.07 | 117 |
| 48 | Triple EMA stack · 1h | trend | 64.67 | -35.33 | 182 | 14.8 | -36.38 | -8.85 | -38.40 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.21 | -35.79 | 483 | 26.5 | -34.83 | -6.44 | -38.51 | 335 |
| 50 | MFI reversion · 1h | reversion | 63.58 | -36.42 | 574 | 32.6 | -33.41 | -4.68 | -39.11 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.50 | -36.51 | 595 | 23.5 | -40.59 | -7.40 | -45.45 | 617 |
| 52 | EMA 9/21 cross · 1h | trend | 61.60 | -38.40 | 323 | 12.7 | -40.29 | -8.37 | -45.69 | 301 |
| 53 | MACD cross · 1h | trend | 60.98 | -39.02 | 513 | 21.1 | -48.65 | -8.58 | -54.28 | 493 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2105 | 25.8 | -29.65 | -4.37 | -32.81 | 285 |
| 55 | CCI reversion · 1h | reversion | 55.41 | -44.59 | 492 | 39.8 | -45.98 | -7.08 | -52.53 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.50 | -46.50 | 1169 | 22.8 | -55.13 | -10.96 | -57.28 | 1167 |
| 57 | Bollinger reversion · 1h | reversion | 52.95 | -47.05 | 422 | 36.7 | -38.88 | -4.66 | -44.99 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.30 | -9.16 | -56.30 | 688 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.49 | -8.53 | -58.60 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -39.80 | -98.89 | 5262 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.48 | -29.39 | -82.02 | 1362 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -40.42 | -93.15 | 2348 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.13 | -28.50 | -89.20 | 1836 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.01 | -30.29 | -89.39 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.00 | -25.07 | -87.31 | 1888 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -44.76 | -97.92 | 3311 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -43.48 | -96.20 | 3290 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -33.58 | -92.68 | 2112 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.79 | -29.84 | -80.61 | 1531 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -56.93 | -99.67 | 6111 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.75 | -32.47 | -91.86 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.00 | -35.42 | -94.04 | 3100 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -63.71 | -99.79 | 5948 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -40.19 | -92.47 | 2170 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.25 | -17.92 | -49.43 | 649 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.21 | -21.68 | -76.50 | 1592 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.12 | -48.07 | -97.13 | 3195 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.12 | -99.03 | 4994 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.31 | -21.39 | -68.04 | 1195 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -39.54 | -93.80 | 2616 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.01 | -5.34 | -51.42 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.91 | -28.63 | -82.16 | 1632 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.66 | -99.71 | 6327 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.46 | -31.43 | -91.47 | 2433 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.55 | -20.69 | -83.59 | 1954 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.50 | -33.27 | -91.53 | 2126 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.00 | -46.38 | -98.03 | 3933 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.26 | -43.21 | -89.26 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.86 | -27.87 | -66.87 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.27 | -22.86 | -69.87 | 1154 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.13 | -19.09 | -84.34 | 1797 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.92 | -50.06 | -97.93 | 4291 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -101.48 | -99.93 | 8147 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.62 | -5.99 | -52.73 | 301 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T19:10 | Agent (aggressive) | buy | LABU | 38.88 | — | following Stochastic reversion, Triple EMA stack, VWAP momentum |
| 2026-12-01T19:10 | Agent | buy | LABU | 15.22 | — | rebalance up |
| 2026-12-01T19:00 | Stochastic reversion · 1h | buy | ETH-USD | 16.77 | — | entry signal |
| 2026-12-01T19:00 | VWAP momentum · 1h | buy | SOL-USD | 1.72 | — | entry signal |
| 2026-12-01T18:55 | Agent (ML meta-label) | sell | UPRO | 14.01 | -0.02 | selected signal exited |
| 2026-12-01T18:50 | Agent (ML meta-label) | buy | UPRO | 14.03 | — | entry |
| 2026-12-01T18:30 | Agent | sell | LABU | 15.12 | 0.22 | rebalance down |
| 2026-12-01T18:30 | Bollinger reversion · 1h | buy | MSFT | 13.23 | — | entry signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | buy | UPRO | 3.56 | — | entry |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | MSTR | 2.14 | 0.00 | exit signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | COIN | 3.14 | -0.00 | exit signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | buy | IWM | 3.20 | — | entry signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 3.20 | 0.26 | rebalance down |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | TQQQ | 3.29 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | NVDA | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | AMD | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | sell | IWM | 4.38 | -0.01 | rebalance down |
| 2026-12-01T18:10 | Agent | buy | IWM | 15.22 | — | following CCI reversion |
| 2026-12-01T18:08 | Agent (rotation) | sell | TEAM | 4.03 | 0.00 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | PAM | 4.06 | 0.03 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | KNOP | 4.32 | 0.39 | selected signal exited |
| 2026-12-01T18:08 | Copy: Insider buying | buy | KYMR | 11.02 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | HOOD | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | ET | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | sell | TEAM | 12.25 | 0.01 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | PAM | 12.34 | 0.09 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | KNOP | 12.01 | 0.85 | target is flat |
| 2026-12-01T18:05 | Agent (aggressive) | buy | TNA | 38.88 | — | following Williams %R |
| 2026-12-01T18:05 | Agent | buy | TNA | 15.19 | — | following Williams %R |
| 2026-12-01T18:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.38 | 0.07 | exit signal |
| 2026-12-01T18:00 | Bollinger breakout · 1h | sell | SOL-USD | 3.53 | -0.01 | exit signal |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | buy | COIN | 3.25 | — | entry |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.50 | -0.05 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TQQQ | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TNA | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | sell | ETH-USD | 5.44 | -0.08 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | sell | BTC-USD | 5.48 | -0.04 | exit signal |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | MSTR | 2.13 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | COIN | 3.14 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | sell | BTC-USD | 5.27 | -0.04 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 19:15:05.000134+00:00 -> 2026-12-01 19:25:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
