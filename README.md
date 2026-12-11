# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T15:40:05.000215+00:00 · 93175 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.84 (-25.16%)

Closed trades 330, win rate 38.5%, fees £8.36, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 14.91 | -0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 19185 decisions in 2790 calls, $0.2538 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T15:40 | 9 / 13 / 8 | cash |  |
| Breezy | 2026-12-11T15:40 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-11T15:40 | 5 / 24 / 1 | COIN 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| ROC + volume | AMD | 1.70 | +9.46% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.49 | 14.48 | 0 | — | 8.99 | 2.98 | -5.82 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.02 | 10.02 | 48 | 41.7 | 4.16 | 0.89 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 101.96 | 1.96 | 0 | — | -0.63 | -0.03 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.84 | 1.84 | 267 | 32.6 | 10.19 | 3.23 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.26 | -3.74 | 0 | — | -4.14 | -0.70 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.30 | -5.70 | 77 | 48.1 | 0.86 | 0.32 | -13.09 | 74 |
| 12 | Hold SPY | benchmark | 94.14 | -5.86 | 0 | — | -9.22 | -2.26 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.20 | -7.80 | 209 | 32.5 | -6.76 | -7.81 | -7.18 | 47 |
| 14 | Agent (rotation) | meta | 90.91 | -9.09 | 326 | 33.1 | -2.37 | -0.56 | -8.83 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.58 | -10.42 | 0 | — | -13.58 | -2.78 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.78 | -13.22 | 578 | 35.1 | -1.82 | -0.42 | -10.11 | 499 |
| 20 | Trend pullback · 1h | trend | 86.36 | -13.64 | 131 | 22.1 | -7.16 | -6.24 | -8.21 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.73 | -20.27 | 150 | 40.0 | -4.66 | -1.25 | -11.99 | 95 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 76.87 | -23.13 | 757 | 32.9 | -13.41 | -3.53 | -17.13 | 661 |
| 26 | VWAP reversion · 1h | reversion | 75.15 | -24.85 | 224 | 40.2 | -23.68 | -4.11 | -25.62 | 157 |
| 27 | Agent | meta | 74.84 | -25.16 | 330 | 38.5 | -20.92 | -4.44 | -23.45 | 220 |
| 28 | Parabolic SAR · 1h | trend | 72.80 | -27.20 | 273 | 30.0 | -25.93 | -5.42 | -27.33 | 187 |
| 29 | Connors RSI(2) · 1h | reversion | 72.59 | -27.41 | 280 | 39.6 | -17.33 | -7.05 | -18.07 | 74 |
| 30 | Volume breakout · 1h | breakout | 71.53 | -28.47 | 235 | 33.6 | -22.55 | -9.39 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.91 | -29.09 | 3 | 0.0 | -21.82 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 70.13 | -29.87 | 32 | 37.5 | -60.16 | -2.92 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.83 | -31.17 | 178 | 24.7 | -30.78 | -7.10 | -30.81 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.57 | -31.43 | 116 | 13.8 | -31.33 | -7.80 | -31.53 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.72 | -32.28 | 331 | 21.1 | -41.27 | -7.06 | -41.67 | 301 |
| 37 | Daily: Momentum burst | daily | 65.01 | -34.99 | 39 | 15.4 | -36.91 | -5.02 | -37.07 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 64.08 | -35.92 | 41 | 26.8 | -62.92 | -4.08 | -63.39 | 36 |
| 39 | Supertrend · 1h | trend | 63.89 | -36.11 | 266 | 21.8 | -40.39 | -6.88 | -40.76 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 62.02 | -37.98 | 258 | 24.8 | -36.69 | -9.10 | -36.71 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.21 | -38.79 | 243 | 16.9 | -39.77 | -8.00 | -40.13 | 182 |
| 43 | Donchian 20/10 · 1h | breakout | 60.50 | -39.50 | 227 | 19.4 | -38.45 | -7.53 | -39.08 | 181 |
| 44 | Stochastic reversion · 1h | reversion | 60.07 | -39.93 | 530 | 36.8 | -38.97 | -4.00 | -40.32 | 452 |
| 45 | EMA 20/50 cross · 1h | trend | 59.59 | -40.41 | 168 | 9.5 | -37.43 | -9.42 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 58.94 | -41.06 | 7 | 14.3 | -44.28 | -5.02 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.93 | -41.07 | 689 | 25.1 | -42.40 | -7.26 | -43.31 | 598 |
| 48 | OBV trend · 1h | momentum | 57.55 | -42.45 | 413 | 19.4 | -41.53 | -9.27 | -41.55 | 201 |
| 49 | ROC + volume · 1h | momentum | 57.02 | -42.98 | 557 | 27.1 | -40.34 | -7.19 | -40.59 | 316 |
| 50 | Triple EMA stack · 1h | trend | 56.71 | -43.29 | 217 | 14.3 | -39.40 | -9.03 | -39.48 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 55.67 | -44.33 | 368 | 13.9 | -40.63 | -8.26 | -40.66 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.93 | -48.07 | 659 | 32.3 | -40.82 | -5.76 | -43.41 | 188 |
| 53 | MACD cross · 1h | trend | 51.51 | -48.49 | 598 | 22.2 | -54.72 | -8.60 | -54.95 | 494 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.29 | -9.89 | -61.69 | 681 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.57 | -9.33 | -57.98 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.07 | -37.74 | -99.07 | 5397 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.07 | -29.84 | -84.09 | 1379 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.24 | -41.14 | -93.24 | 2290 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.85 | -26.52 | -90.87 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.73 | -30.16 | -89.75 | 2154 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.02 | -25.10 | -85.02 | 1748 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -42.76 | -97.91 | 3334 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -42.18 | -95.91 | 3178 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.48 | -33.16 | -92.48 | 2146 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.19 | -28.32 | -78.42 | 1471 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.52 | -99.76 | 6315 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.82 | -32.18 | -92.83 | 2430 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.33 | -33.83 | -93.36 | 2948 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.08 | -99.79 | 5907 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.59 | -37.14 | -92.60 | 2138 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.42 | -50.03 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.85 | -23.03 | -82.05 | 1746 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.20 | -11.24 | -59.77 | 1126 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.53 | -96.60 | 3017 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.59 | -3.71 | -37.59 | 203 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.01 | -7.47 | -51.16 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -54.93 | -99.25 | 5139 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.93 | -21.21 | -70.11 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.20 | -37.60 | -94.23 | 2623 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.99 | -4.84 | -43.60 | 433 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.06 | -4.99 | -47.98 | 268 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.52 | -28.64 | -82.57 | 1555 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.17 | -99.77 | 6450 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.25 | -29.67 | -93.35 | 2561 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.51 | -21.47 | -86.67 | 2061 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -29.16 | -92.05 | 2150 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.83 | -98.45 | 4061 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.99 | -43.07 | -90.99 | 2232 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.85 | -26.80 | -65.93 | 745 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.87 | -19.95 | -67.96 | 1077 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.20 | -16.92 | -87.33 | 1869 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.31 | -98.37 | 4438 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.42 | -99.92 | 7936 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.40 | -5.27 | -44.92 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T15:35 | Day trade: Stocks in Play ORB | buy | UPRO | 23.07 | — | entry |
| 2026-12-11T15:35 | Day trade: Stocks in Play ORB | buy | META | 23.07 | — | entry |
| 2026-12-11T15:35 | Opening range 30m | buy | UPRO | 7.23 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | TNA | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | TECL | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | SPY | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | SOXL | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | META | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | IWM | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | AMZN | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | AMD | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | sell | TQQQ | 14.54 | 0.07 | rebalance down |
| 2026-12-11T15:35 | Opening range 30m | sell | QQQ | 14.47 | 0.01 | rebalance down |
| 2026-12-11T15:35 | Opening range 30m | sell | LABU | 14.41 | -0.05 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | buy | UPRO | 6.40 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | TNA | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | TECL | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | SPY | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | META | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | IWM | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | AMZN | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | sell | TQQQ | 5.28 | 0.02 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | SOXL | 9.04 | 0.07 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | QQQ | 8.94 | 0.01 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | LABU | 12.69 | -0.04 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | AMD | 8.97 | 0.11 | rebalance down |
| 2026-12-11T15:35 | Gap and go | buy | META | 25.52 | — | entry signal |
| 2026-12-11T15:30 | Day trade: Stocks in Play ORB | buy | TNA | 23.05 | — | entry |
| 2026-12-11T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 109.56 | — | entry |
| 2026-12-11T15:30 | Agent (aggressive) | buy | SQQQ | 39.96 | — | following Bollinger reversion |
| 2026-12-11T15:30 | Agent | buy | SQQQ | 14.98 | — | following Bollinger reversion |
| 2026-12-11T15:30 | MFI reversion · 1h | buy | SPY | 7.76 | — | entry signal |
| 2026-12-11T15:30 | MFI reversion · 1h | buy | AMZN | 10.35 | — | entry signal |
| 2026-12-11T15:30 | MFI reversion · 1h | sell | LABU | 2.62 | -0.11 | rebalance down |
| 2026-12-11T15:30 | MFI reversion · 1h | sell | ETH-USD | 2.59 | -0.01 | rebalance down |
| 2026-12-11T15:30 | Stochastic reversion · 1h | buy | TNA | 3.33 | — | entry signal |
| 2026-12-11T15:30 | Stochastic reversion · 1h | buy | PLTR | 3.33 | — | entry signal |
| 2026-12-11T15:30 | Stochastic reversion · 1h | buy | IWM | 3.33 | — | entry signal |
| 2026-12-11T15:30 | Stochastic reversion · 1h | buy | BITX | 3.33 | — | entry signal |
| 2026-12-11T15:30 | Stochastic reversion · 1h | sell | META | 3.01 | 0.13 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 15:40:05.000215+00:00 -> 2026-12-11 15:50:05.000215+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
