# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T20:15:05.000154+00:00 · 80719 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.87 (-24.13%)

Closed trades 268, win rate 35.8%, fees £7.22, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 30.35 | +0.13 |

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

Today: 37161 decisions in 3096 calls, $0.4588 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T20:15 | 4 / 11 / 15 | cash |  |
| Breezy | 2026-12-01T20:15 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-01T20:15 | 3 / 20 / 7 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.12 | 16.12 | 0 | — | 15.53 | 5.19 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.56 | 4.57 | 0 | — | 6.00 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.38 | 2.38 | 70 | 45.7 | 9.58 | 1.52 | -16.77 | 63 |
| 6 | Gap and go | momentum | 100.07 | 0.07 | 245 | 31.0 | 4.36 | 1.46 | -5.59 | 224 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.11 | -0.89 | 0 | — | -0.53 | 0.03 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.95 | -2.05 | 251 | 30.7 | 4.75 | 1.58 | -4.98 | 178 |
| 11 | Hold SPY | benchmark | 97.81 | -2.19 | 0 | — | -3.02 | -0.68 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.16 | -2.84 | 26 | 19.2 | -1.57 | -1.08 | -6.24 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.19 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.77 | -5.23 | 180 | 32.8 | -1.93 | -2.13 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.10 | -6.90 | 0 | — | -8.51 | -1.73 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.91 | -8.09 | 28 | 39.3 | -43.10 | -1.68 | -67.33 | 22 |
| 18 | Trend pullback · 1h | trend | 90.72 | -9.28 | 120 | 24.2 | -4.19 | -3.35 | -6.82 | 18 |
| 19 | Opening range 30m | breakout | 90.67 | -9.33 | 515 | 35.1 | -2.09 | -0.53 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.25 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.55 | -16.45 | 21 | 19.0 | -15.51 | -3.52 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.74 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Opening range 15m | breakout | 81.83 | -18.17 | 654 | 32.6 | -12.37 | -3.24 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.69 | -5.83 | -16.63 | 66 |
| 27 | Parabolic SAR · 1h | trend | 79.19 | -20.81 | 230 | 28.7 | -24.63 | -5.70 | -28.40 | 179 |
| 28 | Volume breakout · 1h | breakout | 79.15 | -20.85 | 200 | 34.0 | -18.01 | -7.63 | -20.24 | 65 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.93 | -2.88 | -13.76 | 87 |
| 30 | Agent | meta | 75.87 | -24.13 | 268 | 35.8 | -24.99 | -5.51 | -26.51 | 195 |
| 31 | Keltner breakout · 1h | breakout | 75.72 | -24.28 | 148 | 23.6 | -23.01 | -5.71 | -26.16 | 151 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.42 | -24.57 | 3 | 0.0 | -17.05 | -1.83 | -33.66 | 1 |
| 33 | Connors RSI(2) · 1h | reversion | 75.30 | -24.70 | 257 | 39.7 | -15.38 | -6.94 | -15.59 | 63 |
| 34 | Max aggression: 1-day momentum | meta | 75.18 | -24.82 | 36 | 30.6 | -50.78 | -2.95 | -63.62 | 36 |
| 35 | ADX DI cross · 1h | trend | 75.07 | -24.93 | 277 | 19.9 | -33.62 | -5.90 | -38.27 | 285 |
| 36 | Donchian 55/20 · 1h | breakout | 74.81 | -25.20 | 98 | 12.2 | -26.31 | -6.79 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 74.20 | -25.80 | 121 | 14.9 | -24.34 | -5.93 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 73.03 | -26.97 | 31 | 16.1 | -30.43 | -4.09 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.08 | -28.92 | 225 | 18.7 | -36.38 | -6.49 | -42.32 | 218 |
| 40 | Hold BTC | benchmark | 70.42 | -29.58 | 3 | 0.0 | -28.03 | -4.81 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.25 | -30.75 | 225 | 23.1 | -29.76 | -7.79 | -32.25 | 206 |
| 42 | MACD zero-line · 1h | trend | 67.80 | -32.20 | 206 | 16.5 | -28.80 | -7.08 | -33.32 | 191 |
| 43 | OBV trend · 1h | momentum | 67.04 | -32.96 | 344 | 19.2 | -35.92 | -8.85 | -38.09 | 209 |
| 44 | Stochastic reversion · 1h | reversion | 66.92 | -33.08 | 436 | 40.4 | -33.18 | -3.46 | -42.28 | 414 |
| 45 | RSI momentum · 1h | momentum | 66.17 | -33.83 | 209 | 15.3 | -36.50 | -7.47 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.29 | -34.71 | 190 | 16.8 | -35.10 | -7.33 | -40.45 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.80 | -35.20 | 138 | 9.4 | -33.04 | -9.14 | -34.86 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.68 | -35.32 | 182 | 14.8 | -35.52 | -8.68 | -37.62 | 153 |
| 49 | ROC + volume · 1h | momentum | 64.20 | -35.80 | 484 | 26.4 | -34.52 | -6.36 | -38.13 | 336 |
| 50 | Heikin-Ashi · 1h | trend | 63.41 | -36.59 | 596 | 23.5 | -40.64 | -7.41 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.21 | -36.79 | 575 | 32.7 | -33.78 | -4.78 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.78 | -38.22 | 323 | 12.7 | -39.72 | -8.06 | -45.67 | 302 |
| 53 | MACD cross · 1h | trend | 61.04 | -38.96 | 514 | 21.0 | -48.35 | -8.50 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2105 | 25.8 | -24.90 | -2.99 | -29.37 | 267 |
| 55 | CCI reversion · 1h | reversion | 55.35 | -44.65 | 492 | 39.8 | -46.31 | -7.14 | -52.67 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.64 | -46.36 | 1170 | 22.8 | -54.81 | -10.77 | -57.18 | 1166 |
| 57 | Bollinger reversion · 1h | reversion | 52.95 | -47.05 | 422 | 36.7 | -38.74 | -4.63 | -44.87 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.08 | -9.09 | -57.21 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.01 | -8.57 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.66 | -98.89 | 5236 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.64 | -29.68 | -82.16 | 1354 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -40.92 | -93.17 | 2351 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -28.57 | -89.23 | 1823 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.07 | -30.47 | -89.44 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.00 | -25.09 | -87.27 | 1891 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -44.96 | -97.91 | 3315 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.18 | -43.46 | -96.21 | 3276 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.56 | -33.72 | -92.57 | 2107 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.82 | -29.87 | -80.63 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.23 | -99.67 | 6099 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.71 | -32.38 | -91.83 | 2432 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.02 | -35.26 | -94.02 | 3096 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -63.90 | -99.79 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -40.75 | -92.49 | 2168 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.24 | -17.99 | -49.23 | 649 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.89 | -21.45 | -76.17 | 1593 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.11 | -48.12 | -97.11 | 3191 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.22 | -99.03 | 4994 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.52 | -21.66 | -68.05 | 1198 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -39.53 | -93.80 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.18 | -5.37 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.00 | -28.48 | -82.29 | 1628 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.72 | -99.71 | 6319 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.44 | -31.37 | -91.44 | 2433 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.39 | -20.53 | -83.42 | 1948 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -33.59 | -91.65 | 2106 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -46.71 | -98.04 | 3936 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.23 | -43.16 | -89.23 | 2145 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.71 | -27.92 | -66.71 | 770 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.43 | -22.99 | -70.06 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.17 | -19.14 | -84.34 | 1797 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.91 | -49.84 | -97.92 | 4293 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -100.94 | -99.93 | 8153 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.47 | -5.99 | -52.48 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T20:15 | Agent | buy | LABU | 15.14 | — | rebalance up |
| 2026-12-01T20:10 | Agent (aggressive) | sell | TNA | 38.91 | 0.04 | selected signal exited |
| 2026-12-01T20:10 | Agent | sell | TNA | 15.20 | 0.01 | selected signal exited |
| 2026-12-01T20:10 | Agent | sell | IWM | 15.21 | -0.01 | selected signal exited |
| 2026-12-01T20:10 | Opening range 15m | buy | TNA | 1.11 | — | entry |
| 2026-12-01T20:10 | Opening range 15m | buy | LABU | 5.46 | — | entry |
| 2026-12-01T20:10 | Opening range 15m | sell | MSTR | 6.56 | -0.15 | exit signal |
| 2026-12-01T20:05 | Agent (aggressive) | sell | LABU | 38.84 | -0.03 | selected signal exited |
| 2026-12-01T20:05 | Agent | sell | LABU | 15.16 | 0.08 | rebalance down |
| 2026-12-01T20:00 | ROC + volume · 1h | buy | SPY | 1.33 | — | entry |
| 2026-12-01T20:00 | ROC + volume · 1h | buy | SOL-USD | 2.92 | — | entry |
| 2026-12-01T20:00 | ROC + volume · 1h | sell | BTC-USD | 3.92 | -0.02 | exit signal |
| 2026-12-01T19:55 | MFI reversion · 1h | sell | MSTR | 16.78 | 1.17 | target is flat |
| 2026-12-01T19:50 | Agent (rotation) | buy | LABU | 2.18 | — | following Stochastic reversion, Triple EMA stack, VWAP momentum |
| 2026-12-01T19:30 | Agent (rotation) | sell | LABU | 2.27 | -0.04 | selected signal exited |
| 2026-12-01T19:30 | Connors RSI(2) · 1h | sell | AAPL | 18.91 | 0.06 | exit signal |
| 2026-12-01T19:30 | OBV trend · 1h | buy | AMZN | 3.94 | — | entry signal |
| 2026-12-01T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.35 | 0.10 | rebalance down |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | XRP-USD | 1.06 | — | entry |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | AAPL | 3.15 | — | entry signal |
| 2026-12-01T19:30 | VWAP momentum · 1h | sell | TSLA | 4.21 | 0.12 | exit signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | buy | AMZN | 1.22 | — | entry signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | sell | NVDA | 1.22 | -0.01 | exit signal |
| 2026-12-01T19:30 | MACD cross · 1h | sell | LABU | 1.58 | -0.03 | exit signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 2.54 | — | entry |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TECL | 3.81 | — | entry signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 3.81 | — | entry signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | QQQ | 3.36 | 0.06 | rebalance down |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | META | 3.48 | 0.09 | rebalance down |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | IWM | 3.32 | 0.02 | rebalance down |
| 2026-12-01T19:30 | Opening range 15m | buy | SPY | 1.51 | — | entry |
| 2026-12-01T19:30 | Opening range 15m | sell | LABU | 1.51 | -0.02 | exit signal |
| 2026-12-01T19:20 | Volume breakout · 1h | buy | MSTR | 11.33 | — | entry |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | TQQQ | 3.32 | 0.02 | target is flat |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | NVDA | 8.76 | -0.01 | target is flat |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | AMD | 8.85 | 0.08 | target is flat |
| 2026-12-01T19:10 | Agent (aggressive) | buy | LABU | 38.88 | — | following Stochastic reversion, Triple EMA stack, VWAP momentum |
| 2026-12-01T19:10 | Agent | buy | LABU | 15.22 | — | rebalance up |
| 2026-12-01T19:00 | Stochastic reversion · 1h | buy | ETH-USD | 16.77 | — | entry signal |
| 2026-12-01T19:00 | VWAP momentum · 1h | buy | SOL-USD | 1.72 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 20:15:05.000154+00:00 -> 2026-12-01 20:25:05.000154+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
